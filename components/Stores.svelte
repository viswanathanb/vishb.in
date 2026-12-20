<!-- Two stores side by side. The list inside alternates: App Store, Google Play, App Store, ...
     so matching steps share a row. On a phone they stack, each with its store's name. -->
<script>
    import ServiceIcon from './ServiceIcon.svelte';
</script>

<div class="stores">
    <div class="heads" aria-hidden="true">
        <span><ServiceIcon name="appstore" /> App Store</span>
        <span><ServiceIcon name="googleplay" /> Google Play</span>
    </div>
    <slot />
</div>

<style>
    .stores {
        margin: 1rem 0 1.5rem;
    }
    .heads {
        display: none;
        font-weight: 650;
    }
    .stores :global(ul) {
        display: grid;
        grid-template-columns: minmax(0, 1fr);
        margin: 0;
        padding: 0;
        list-style: none;
    }
    .stores :global(ul > li) {
        margin: 0 !important;
        padding: 0.5rem 0.5rem 0.5rem 1.75rem;
        border-top: 1px solid rgb(128 128 128 / 0.25);
    }
    /* No step in this store: an empty place in the row, and nothing at all on a phone. */
    .stores :global(li:not(.task-list-item)) {
        display: none;
        opacity: 0.6;
    }
    .stores :global(li::before) {
        display: block;
        font-size: 0.75rem;
        opacity: 0.7;
        padding-left: 1.2rem;
        background: url(/publish-app/icons/appstore.svg) left center / 0.85rem no-repeat;
        content: 'App Store';
    }
    .stores :global(li:nth-child(even)::before) {
        background-image: url(/publish-app/icons/googleplay.svg);
        content: 'Google Play';
    }
    @media (min-width: 768px) {
        .heads,
        .stores :global(ul) {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            column-gap: 2rem;
        }
        .heads {
            padding: 0 0 0.4rem 0.25rem;
        }
        .stores :global(li:not(.task-list-item)) {
            display: block;
        }
        .stores :global(li::before),
        .stores :global(li:nth-child(even)::before) {
            content: none;
        }
    }
</style>
