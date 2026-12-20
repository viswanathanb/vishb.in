<script>
    // Makes the page's "- [ ]" boxes tickable and remembers them in this browser.
    import { onMount } from 'svelte';

    const KEY = 'publish-app-checklist';
    let boxes = [];
    let done = 0;

    // A box is known by its text, so adding or moving items keeps the other ticks.
    const id = (box) => box.closest('li').textContent.trim().slice(0, 80);

    function save() {
        const ticked = boxes.filter((b) => b.checked);
        done = ticked.length;
        try {
            localStorage.setItem(KEY, JSON.stringify(ticked.map(id)));
        } catch {
            // Private browsing: the ticks last until the page closes.
        }
    }

    function clear() {
        boxes.forEach((b) => (b.checked = false));
        save();
    }

    onMount(() => {
        let saved = [];
        try {
            saved = JSON.parse(localStorage.getItem(KEY)) || [];
        } catch {
            // Nothing saved.
        }
        boxes = [...document.querySelectorAll('li input[type="checkbox"]')];
        boxes.forEach((b) => {
            b.disabled = false;
            b.checked = saved.includes(id(b));
            b.setAttribute('aria-label', id(b));
            b.addEventListener('change', save);
        });
        done = boxes.filter((b) => b.checked).length;
        return () => boxes.forEach((b) => b.removeEventListener('change', save));
    });
</script>

{#if boxes.length}
    <p class="progress">
        <strong>{done} of {boxes.length}</strong> done
        {#if done}<button on:click={clear}>Clear all</button>{/if}
    </p>
{/if}

<style>
    .progress {
        margin: 1rem 0;
    }
    button {
        margin-left: 0.75rem;
        text-decoration: underline;
    }
    :global(li.task-list-item) {
        position: relative;
        margin-left: 0;
        padding-left: 1.75rem;
        list-style: none;
    }
    :global(ul:has(> li.task-list-item)) {
        margin-left: 0;
        padding-left: 0;
    }
    :global(li.task-list-item > input[type='checkbox']) {
        position: absolute;
        left: 0.25rem;
        top: 0.25rem;
        width: 1rem;
        height: 1rem;
        margin: 0;
        cursor: pointer;
    }
    :global(.stores li.task-list-item > input[type='checkbox']) {
        top: 0.75rem;
    }
</style>
