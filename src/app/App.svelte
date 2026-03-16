<script lang="ts">
  import { flip } from 'svelte/animate';
  import {v4 as uuid} from 'uuid';

  let statuses: string[] = [];
  let newStatus = '';
  let showSettings = false;
  let editingIndex: number | null = null;
  let editValue = '';
  let draggedIndex: number | null = null;
  let dragOverIndex: number | null = null;

  const handleAddStatus = () => {
    const status = newStatus.trim();
    if (status) {
      statuses = [...statuses, status];
      newStatus = '';
    }
  };

  const handleEditStatus = (index: number) => {
    editingIndex = index;
    editValue = statuses[index];
  };

  const handleSaveEdit = () => {
    if (editingIndex !== null && editValue.trim()) {
      statuses = statuses.map((s, i) => 
        i === editingIndex ? editValue.trim() : s
      );
      editingIndex = null;
      editValue = '';
    }
  };

  const handleDeleteStatus = (index: number) => {
    statuses = statuses.filter((_, i) => i !== index);
    if (editingIndex === index) editingIndex = null;
  };

  const handleCancelEdit = () => {
    editingIndex = null;
    editValue = '';
  };

  // Drag and drop функции
  const handleDragStart = (index: number) => {
    draggedIndex = index;
  };

  const handleDragOver = (index: number) => {
    if (draggedIndex === null || draggedIndex === index) return;
    dragOverIndex = index;
  };

  const handleDragEnd = () => {
    if (draggedIndex !== null && dragOverIndex !== null && draggedIndex !== dragOverIndex) {
      const newStatuses = [...statuses];
      const [movedItem] = newStatuses.splice(draggedIndex, 1);
      newStatuses.splice(dragOverIndex, 0, movedItem);
      statuses = newStatuses;
    }

    draggedIndex = null;
    dragOverIndex = null;
  };

  const handleDragLeave = () => {
    dragOverIndex = null;
  };
</script>

<main>
  <header>
    <h1>Ticket Tracker</h1>
    <div class="headerRight">
      <button 
        on:click={() => showSettings = !showSettings} 
        class="configureBoardBtn"
      >
        {showSettings ? 'Закрыть' : 'Настроить доску'}
      </button>
      
      {#if showSettings}
        <div class="boardSettings">
          <h3>Настройка статусов</h3>
          
          <div class="statusList">
            {#if statuses.length === 0}
              <p class="emptyMessage">Нет статусов. Добавьте первый статус</p>
            {/if}
            
            {#each statuses as status, index (status)}
              <div
                role="listitem"
                class="statusItem"
                class:dragging={draggedIndex === index}
                class:drag-over={dragOverIndex === index}
                draggable={editingIndex !== index}
                on:dragstart={() => handleDragStart(index)}
                on:dragover|preventDefault={() => handleDragOver(index)}
                on:dragend={handleDragEnd}
                on:dragleave={handleDragLeave}
                animate:flip={{ duration: 200 }}
              >
                {#if editingIndex === index}
                  <input 
                    type="text" 
                    bind:value={editValue}
                    on:keydown={(e) => e.key === 'Enter' && handleSaveEdit()}
                  />
                  <div class="buttonGroup">
                    <button on:click={handleSaveEdit} class="save" title="Сохранить">💾</button>
                    <button on:click={handleCancelEdit} class="cancel" title="Отменить">✖</button>
                  </div>
                {:else}
                  <span class="dragHandle" title="Перетащить для изменения порядка">⋮⋮</span>
                  <span class="statusName">{status}</span>
                  <div class="buttonGroup">
                    <button on:click={() => handleEditStatus(index)} class="edit" title="Редактировать">✏️</button>
                    <button on:click={() => handleDeleteStatus(index)} class="delete" title="Удалить">🗑️</button>
                  </div>
                {/if}
              </div>
            {/each}
          </div>

          <div class="addStatus">
            <input 
              type="text" 
              bind:value={newStatus} 
              placeholder="Новый статус"
              on:keydown={(e) => e.key === 'Enter' && handleAddStatus()}
            />
            <button 
              on:click={handleAddStatus} 
              class="addStatusBtn"
              disabled={!newStatus.trim()}
            >
              ➕ Добавить
            </button>
          </div>
        </div>
      {/if}
    </div>
  </header>
</main>

<style>
  main {
    width: 100vw;
    height: 100vh;
  }

  header {
    display: flex;
    justify-content: space-between;
    padding: 20px;
    width: 100%;
    box-sizing: border-box;
    background: #f8f9fa;
    border-bottom: 1px solid #e9ecef;
  }

  h1 {
    margin: 0;
    font-size: 24px;
    color: #2c3e50;
  }

  .headerRight {
    position: relative;
  }

  .configureBoardBtn {
    padding: 8px 16px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    transition: background 0.2s;
  }

  .configureBoardBtn:hover {
    background: #0056b3;
  }

  .boardSettings {
    position: absolute;
    right: 0;
    top: 50px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 8px 30px rgba(0,0,0,0.15);
    padding: 20px;
    z-index: 1000;
    border: 1px solid #e9ecef;
  }

  .boardSettings h3 {
    margin: 0 0 16px 0;
    font-size: 16px;
    color: #2c3e50;
  }

  .statusList {
    max-height: 300px;
    overflow-y: auto;
    margin-bottom: 16px;
  }

  .emptyMessage {
    color: #adb5bd;
    font-style: italic;
    text-align: center;
    padding: 20px;
    margin: 0;
  }

  .statusItem {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px;
    border-bottom: 1px solid #e9ecef;
    animation: slideIn 0.2s ease;
    background: white;
    cursor: grab;
    user-select: none;
    transition: background-color 0.2s, transform 0.2s, box-shadow 0.2s;
  }

  .statusItem.dragging {
    opacity: 0.5;
    background: #e9ecef;
    cursor: grabbing;
  }

  .statusItem.drag-over {
    border-bottom: 2px solid #007bff;
    background: #f0f7ff;
  }

  .statusItem:active {
    cursor: grabbing;
  }

  @keyframes slideIn {
    from {
      opacity: 0;
      transform: translateY(-10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .statusItem:last-child {
    border-bottom: none;
  }

  .dragHandle {
    color: #adb5bd;
    font-size: 20px;
    line-height: 1;
    cursor: grab;
    padding: 0 4px;
    user-select: none;
  }

  .dragHandle:hover {
    color: #495057;
  }

  .statusName {
    flex: 1;
    font-size: 14px;
    color: #495057;
  }

  .buttonGroup {
    display: flex;
    gap: 4px;
  }

  .edit, .delete, .save, .cancel {
    padding: 4px 8px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.2s;
    background: transparent;
  }

  .edit:hover {
    background: #e9ecef;
  }

  .delete:hover {
    background: #fee2e2;
    color: #dc2626;
  }

  .save:hover {
    background: #d4edda;
    color: #28a745;
  }

  .cancel:hover {
    background: #f8d7da;
    color: #dc3545;
  }

  .statusItem input {
    flex: 1;
    padding: 6px 8px;
    border: 2px solid #007bff;
    border-radius: 4px;
    font-size: 14px;
    outline: none;
  }

  .addStatus {
    display: flex;
    gap: 8px;
    margin-top: 16px;
    padding-top: 16px;
    border-top: 1px solid #e9ecef;
  }

  .addStatus input {
    flex: 1;
    padding: 8px 12px;
    border: 1px solid #ced4da;
    border-radius: 6px;
    font-size: 14px;
    outline: none;
    transition: border-color 0.2s;
  }

  .addStatus input:focus {
    border-color: #007bff;
  }

  .addStatusBtn {
    padding: 8px 16px;
    background: #28a745;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    white-space: nowrap;
    transition: background 0.2s;
  }

  .addStatusBtn:hover:not(:disabled) {
    background: #218838;
  }

  .addStatusBtn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
</style>
