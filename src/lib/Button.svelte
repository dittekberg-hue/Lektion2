<script>
    let { children, onclick } = $props();
</script>

<!--Her lader click-handleren på <button>-elementet gå videre til vores komponent -
Desuden sørger vi for at Tekst i vores Button komponent vises på vores <button>
element med @render -->
<button class="btn btn-primary m-2" {onclick}>{@render
children()}</button>