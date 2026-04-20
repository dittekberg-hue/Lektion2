<script>
    let{value = $bindable('') } = $props();
</script>

<!--Her laver vi en komponent hvor værdien af <input>-elementet er bundet til attribut
på vores eget element - Det vil sige at når input'ets værdi opdateres, opdateres
værdien af value også-->
<input class="input m-2" bind:value placeholder="Brugernavn" /> 


