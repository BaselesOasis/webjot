<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { FileText, Plus, Trash2, Menu, Edit3, Search, Moon, Sun, Monitor, HelpCircle, Palette } from '@lucide/svelte';
  import * as djot from '@djot/djot';

  interface Note {
    id: string;
    title: string;
    content: string;
    updatedAt: number;
  }

  interface EditBlock {
    id: string;
    text: string;
  }

  let notes = $state<Note[]>([]);
  let activeNoteId = $state<string | null>(null);
  let isSidebarOpen = $state(false);
  let isHelpOpen = $state(false);

  let searchQuery = $state('');
  let filteredNotes = $derived(notes.filter(n => {
    const q = searchQuery.toLowerCase();
    const t = (n.title || '').toLowerCase();
    const c = (n.content || '').toLowerCase();
    return t.includes(q) || c.includes(q);
  }));

  let theme = $state<'light' | 'dark' | 'auto'>('auto');
  let primaryColor = $state('#017fc0'); // Default Pico blue
  
  let activeNote = $derived(notes.find(n => n.id === activeNoteId));
  
  let editBlocks = $state<EditBlock[]>([]);
  let activeBlockId = $state<string | null>(null);

  // Focus tracking state
  let focusBlockId = $state<string | null>(null);
  let focusPosition = $state<number | 'start' | 'end'>('end');

  // Load notes and preferences
  onMount(() => {
    const savedTheme = localStorage.getItem('webjot-theme');
    if (savedTheme) theme = savedTheme as any;
    
    const savedColor = localStorage.getItem('webjot-color');
    if (savedColor) primaryColor = savedColor;

    const saved = localStorage.getItem('webjot-notes');
    if (saved) {
      notes = JSON.parse(saved);
      if (notes.length > 0) selectNote(notes[0].id);
    } else {
      const welcome: Note = {
        id: crypto.randomUUID(),
        title: 'Welcome to WebJot',
        content: '# Welcome to WebJot\n\nThis is an offline-capable note app using **djot** markup!\n\n## Custom Live Preview\n- Click on any block to edit its raw djot syntax.\n- Press **Enter** to start a new block.\n- Press **Backspace** at the start of a block to merge it.\n- Lists will auto-continue when you press Enter!\n\n> Try editing this blockquote to see it in raw form.',
        updatedAt: Date.now()
      };
      notes = [welcome];
      selectNote(welcome.id);
      saveNotes();
    }
  });

  $effect(() => {
    localStorage.setItem('webjot-theme', theme);
    if (theme === 'auto') {
      document.documentElement.removeAttribute('data-theme');
    } else {
      document.documentElement.setAttribute('data-theme', theme);
    }
  });

  $effect(() => {
    localStorage.setItem('webjot-color', primaryColor);
    document.documentElement.style.setProperty('--pico-primary', primaryColor);
    document.documentElement.style.setProperty('--pico-primary-background', primaryColor);
    document.documentElement.style.setProperty('--pico-primary-hover', primaryColor);
    document.documentElement.style.setProperty('--pico-primary-focus', primaryColor + '40'); // Add transparency
  });

  function saveNotes() {
    localStorage.setItem('webjot-notes', JSON.stringify(notes));
  }

  function selectNote(id: string) {
    activeNoteId = id;
    const note = notes.find(n => n.id === id);
    if (note) {
      initBlocks(note.content);
    }
    activeBlockId = null;
    isSidebarOpen = false;
  }

  function initBlocks(content: string) {
    const ast = djot.parse(content || '', { sourcePositions: true });
    if (ast.children.length === 0) {
      editBlocks = [{ id: crypto.randomUUID(), text: '' }];
    } else {
      editBlocks = ast.children.map(child => ({
        id: crypto.randomUUID(),
        text: content.substring(child.pos.start.offset, child.pos.end.offset)
      }));
    }
  }

  function createNote() {
    const newNote: Note = {
      id: crypto.randomUUID(),
      title: 'Untitled Note',
      content: '',
      updatedAt: Date.now()
    };
    notes = [newNote, ...notes];
    selectNote(newNote.id);
    saveNotes();
  }

  function updateActiveNote() {
    if (!activeNote) return;
    const idx = notes.findIndex(n => n.id === activeNote!.id);
    if (idx !== -1) {
      const newContent = editBlocks.map(b => b.text).join('\n\n');
      notes[idx].content = newContent;
      notes[idx].updatedAt = Date.now();
      notes = [...notes]; // force reactivity
      saveNotes();
    }
  }

  function updateNoteTitle(newTitle: string) {
    if (!activeNote) return;
    const idx = notes.findIndex(n => n.id === activeNote!.id);
    if (idx !== -1) {
      notes[idx].title = newTitle;
      notes[idx].updatedAt = Date.now();
      notes = [...notes]; // force reactivity
      saveNotes();
    }
  }

  function deleteNote(id: string) {
    notes = notes.filter(n => n.id !== id);
    if (activeNoteId === id) {
      if (notes.length > 0) {
        selectNote(notes[0].id);
      } else {
        activeNoteId = null;
        editBlocks = [];
      }
    }
    saveNotes();
  }

  // Svelte 5 reactive effect to focus textareas after render
  $effect(() => {
    if (focusBlockId) {
      setTimeout(() => {
        const el = document.getElementById(`textarea-${focusBlockId}`) as HTMLTextAreaElement;
        if (el) {
          el.focus();
          let pos = 0;
          if (focusPosition === 'start') {
            pos = 0;
          } else if (focusPosition === 'end') {
            pos = el.value.length;
          } else if (typeof focusPosition === 'number') {
            pos = focusPosition;
          }
          el.setSelectionRange(pos, pos);
          focusBlockId = null; // Clear trigger
        }
      }, 10);
    }
  });

  // List marker helpers
  function getListPrefix(text: string): string {
    const match = text.match(/^(\s*[-*]\s+|\s*\d+\.\s+)/);
    if (match) {
      const marker = match[1];
      const numMatch = marker.match(/^(\s*)(\d+)(\.\s+)/);
      if (numMatch) {
        const space = numMatch[1];
        const num = parseInt(numMatch[2], 10) + 1;
        const dot = numMatch[3];
        return `${space}${num}${dot}`;
      }
      return marker;
    }
    return '';
  }

  function handleKeyDown(e: KeyboardEvent, index: number) {
    const target = e.currentTarget as HTMLTextAreaElement;
    const value = target.value;
    const start = target.selectionStart;
    const end = target.selectionEnd;

    if (e.key === 'ArrowUp') {
      const textBeforeCursor = value.substring(0, start);
      if (textBeforeCursor.indexOf('\n') === -1) {
        if (index > 0) {
          e.preventDefault();
          const prevBlock = editBlocks[index - 1];
          activeBlockId = prevBlock.id;
          focusBlockId = prevBlock.id;
          focusPosition = 'end';
        }
      }
    } else if (e.key === 'ArrowDown') {
      const textAfterCursor = value.substring(end);
      if (textAfterCursor.indexOf('\n') === -1) {
        if (index < editBlocks.length - 1) {
          e.preventDefault();
          const nextBlock = editBlocks[index + 1];
          activeBlockId = nextBlock.id;
          focusBlockId = nextBlock.id;
          focusPosition = 'start';
        }
      }
    } else if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      const prefix = getListPrefix(value);
      
      // If pressing Enter on empty list item, clear the marker
      if (
        value.trim() === '-' || 
        value.trim() === '*' || 
        /^\d+\.$/.test(value.trim())
      ) {
        editBlocks[index].text = '';
        editBlocks = [...editBlocks];
        updateActiveNote();
        return;
      }
      
      const textBefore = value.substring(0, start);
      const textAfter = value.substring(end);
      const currentLinePrefix = getListPrefix(textBefore);
      
      editBlocks[index].text = textBefore;
      const newBlock = { id: crypto.randomUUID(), text: currentLinePrefix + textAfter };
      editBlocks.splice(index + 1, 0, newBlock);
      editBlocks = [...editBlocks];
      
      activeBlockId = newBlock.id;
      focusBlockId = newBlock.id;
      focusPosition = currentLinePrefix.length;
      updateActiveNote();
    } else if (e.key === 'Backspace' && start === 0 && end === 0) {
      if (index > 0) {
        e.preventDefault();
        const prevBlock = editBlocks[index - 1];
        const prevLen = prevBlock.text.length;
        
        prevBlock.text += (prevBlock.text.length > 0 && value.length > 0 ? '\n' : '') + value;
        editBlocks.splice(index, 1);
        editBlocks = [...editBlocks];
        
        activeBlockId = prevBlock.id;
        focusBlockId = prevBlock.id;
        focusPosition = prevLen;
        updateActiveNote();
      }
    }
  }

  function getBlockClass(text: string): string {
    const trimmed = text.trim();
    if (trimmed.startsWith('# ')) return 'block-h1';
    if (trimmed.startsWith('## ')) return 'block-h2';
    if (trimmed.startsWith('### ')) return 'block-h3';
    if (trimmed.startsWith('> ')) return 'block-blockquote';
    if (trimmed.startsWith('```')) return 'block-code';
    return 'block-p';
  }

  function handleBodyClick(e: MouseEvent) {
    const target = e.target as HTMLElement;
    if (target.classList.contains('editor-body')) {
      if (editBlocks.length > 0) {
        const lastBlock = editBlocks[editBlocks.length - 1];
        activeBlockId = lastBlock.id;
        focusBlockId = lastBlock.id;
        focusPosition = 'end';
      } else {
        const newBlock = { id: crypto.randomUUID(), text: '' };
        editBlocks = [newBlock];
        activeBlockId = newBlock.id;
        focusBlockId = newBlock.id;
        focusPosition = 'start';
        updateActiveNote();
      }
    }
  }
</script>

<div class="layout">
  <aside class="sidebar" class:open={isSidebarOpen}>
    <div class="sidebar-header">
      <div class="brand">
        <Edit3 size={24} color="var(--pico-primary)" />
        <h2>WebJot</h2>
      </div>
      <button class="outline new-note-btn" aria-label="New Note" onclick={createNote}>
        <Plus size={20} />
      </button>
    </div>
    
    <div class="search-container">
      <Search size={18} class="search-icon" />
      <input type="text" bind:value={searchQuery} placeholder="Search notes..." class="search-input" />
    </div>
    
    <nav class="notes-list">
      {#each filteredNotes as note (note.id)}
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <div class="note-item" class:active={activeNoteId === note.id} onmousedown={() => selectNote(note.id)}>
          <div class="note-item-content">
            <div class="note-details">
              <strong>{note.title || 'Untitled Note'}</strong>
              <small class="note-excerpt">{note.content.replace(/[#*>_`~-]/g, '').trim().substring(0, 50) || 'Empty note'}...</small>
            </div>
            <button class="outline secondary delete-btn" aria-label="Delete Note" onmousedown={(e) => { e.stopPropagation(); deleteNote(note.id); }}>
              <Trash2 size={16} />
            </button>
          </div>
        </div>
      {/each}
      {#if filteredNotes.length === 0}
        <div class="empty-search">
          <p>No notes found.</p>
        </div>
      {/if}
    </nav>

    <div class="sidebar-footer">
      <div class="theme-toggles">
        <button 
          class="outline secondary icon-btn" 
          onclick={() => isHelpOpen = true} 
          aria-label="Cheat Sheet"
          title="djot Cheat Sheet"
        >
          <HelpCircle size={18} />
        </button>
        <button 
          class="outline secondary icon-btn" 
          onclick={() => theme = theme === 'auto' ? 'light' : theme === 'light' ? 'dark' : 'auto'} 
          aria-label="Toggle Theme"
          title="Theme: {theme}"
        >
          {#if theme === 'auto'}
            <Monitor size={18} />
          {:else if theme === 'light'}
            <Sun size={18} />
          {:else}
            <Moon size={18} />
          {/if}
        </button>
      </div>
      <div class="color-picker-container">
        <Palette size={18} />
        <div class="color-picker-wrapper" style="background-color: {primaryColor};">
          <input type="color" bind:value={primaryColor} aria-label="Theme Color" />
        </div>
      </div>
    </div>
  </aside>

  <main class="main-content">
    <header class="mobile-header">
      <button class="outline secondary" aria-label="Toggle Sidebar" onclick={() => isSidebarOpen = !isSidebarOpen}>
        <Menu size={20} />
      </button>
      <div class="brand">
        <Edit3 size={20} color="var(--pico-primary)" />
        <h2>{activeNote ? activeNote.title : 'WebJot'}</h2>
      </div>
    </header>

    {#if activeNote}
      <article class="editor-container">
        <header class="editor-header">
          <input type="text" value={activeNote.title} oninput={(e) => updateNoteTitle(e.currentTarget.value)} placeholder="Note Title" class="title-input" />
        </header>

        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <!-- svelte-ignore a11y_click_events_have_key_events -->
        <div class="editor-body" onclick={handleBodyClick}>
          {#each editBlocks as block, index (block.id)}
            {#if activeBlockId === block.id}
              <div class="textarea-wrapper block-editor {getBlockClass(block.text)}" data-replicated-value={block.text + ' '}>
                <textarea 
                  id="textarea-{block.id}"
                  bind:value={block.text} 
                  oninput={() => updateActiveNote()}
                  onkeydown={(e) => handleKeyDown(e, index)}
                  onblur={() => {
                    updateActiveNote();
                    setTimeout(() => {
                      if (activeBlockId === block.id) activeBlockId = null;
                    }, 150);
                  }}
                  placeholder="Write your block in djot..."
                ></textarea>
              </div>
            {:else}
              <!-- svelte-ignore a11y_no_static_element_interactions -->
              <div class="block-preview djot-content" onmousedown={(e) => {
                e.preventDefault();
                activeBlockId = block.id;
                focusBlockId = block.id;
                focusPosition = 'end';
              }}>
                {@html djot.renderHTML(djot.parse(block.text || ' '))}
              </div>
            {/if}
          {/each}
        </div>
      </article>
    {:else}
      <div class="empty-state">
        <FileText size={48} />
        <h2>No note selected</h2>
        <p>Create a new note or select one from the sidebar.</p>
        <button onclick={createNote}>Create Note</button>
      </div>
    {/if}
  </main>
</div>

{#if isHelpOpen}
  <dialog open>
    <article style="max-width: 600px; width: 100%;">
      <header>
        <strong>djot Cheat Sheet</strong>
      </header>
      <div class="cheatsheet-grid">
        <div class="cs-item"><strong>Headings</strong><code># H1</code> <code>## H2</code></div>
        <div class="cs-item"><strong>Bold</strong><code>**bold**</code></div>
        <div class="cs-item"><strong>Italic</strong><code>*italic*</code> or <code>_italic_</code></div>
        <div class="cs-item"><strong>Strikethrough</strong><code>~strike~</code></div>
        <div class="cs-item"><strong>Highlight</strong><code>&#123;=highlight=&#125;</code></div>
        <div class="cs-item"><strong>Sup/Subscript</strong><code>^sup^</code> <code>~sub~</code></div>
        <div class="cs-item"><strong>Lists</strong><code>- item</code> <code>1. item</code></div>
        <div class="cs-item"><strong>Links</strong><code>[Text](url)</code></div>
        <div class="cs-item"><strong>Images</strong><code>![Alt](url)</code></div>
        <div class="cs-item"><strong>Quotes</strong><code>&gt; quote</code></div>
        <div class="cs-item"><strong>Code Inline</strong><code>`code`</code></div>
        <div class="cs-item"><strong>Code Block</strong><code>```lang</code></div>
        <div class="cs-item"><strong>Math</strong><code>$`e=mc^2`$</code></div>
        <div class="cs-item"><strong>Footnote</strong><code>[^1]</code></div>
      </div>
      <footer>
        <button onclick={() => isHelpOpen = false} style="margin: 0;">Close</button>
      </footer>
    </article>
  </dialog>
{/if}
