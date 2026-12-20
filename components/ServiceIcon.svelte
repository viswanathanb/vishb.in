<!-- A service's logo in its own colour. The files are from Simple Icons (CC0). -->
<script>
    export let name; // appstore, googleplay, revenuecat or googlecloud

    const COLORS = {
        appstore: '#0d96f6',
        googleplay: '#01a36c',
        revenuecat: '#f2545b',
        googlecloud: '#4285f4'
    };
</script>

<span
    class="icon"
    aria-hidden="true"
    style="--icon: url(/publish-app/icons/{name}.svg); background: {COLORS[name]}"
></span>

<style>
    .icon {
        display: inline-block;
        width: 1.1em;
        height: 1.1em;
        margin-right: 0.15em;
        vertical-align: -0.2em;
        -webkit-mask: var(--icon) center / contain no-repeat;
        mask: var(--icon) center / contain no-repeat;
    }
</style>
