<script> //starter javascript-blok
	import { goto } from '$app/navigation'; //henter funktion fra SvelteKit. goto() navigerer til en anden side. 
    import Button from '$lib/Button.svelte'; //importerer vores egen Button-komponent
    import Input from '$lib/Input.svelte'; // importerer vores egen Input-komponent

    //laver state variabler. State betyder: lav en variabel som UI automatisk reagerer på
	let userName = $state(''); //state('') = en tom startværdi - lader bruger at indtaste værdi. 
	let password = $state('');

    // Funktion: login-logik 
	const btnclick = () => { //funktionen kører npr man klikker på knappen
		if (userName === 'admin' && password === 'admin') { //hvis bruger og password = admin, 
			goto('/home'); // sendes bruger til home-siden
		} else { 
			alert('Login failed'); //ellers fail login
		}
	};
</script> 

<!--Nu starter HTML-kode-->
<h1>Welcome to SvelteKit</h1>
<p>
	Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation
</p>

<!--Her oprettes inputkomponent til brugernavn-->
<!--bind:value{} betyder, at det brugeren skriver, gemmes i userName-->
<div>
	<Input bind:value={userName} placeholder="Brugernavn" />
</div>

<!-- Input-komponent til kodeord.
bind:value gemmer det skrevne i password.
type="password" gør, at teksten skjules som prikker -->
<div>
	<Input bind:value={password} placeholder="Kodeord" type="password" />
</div>

<!-- Button-komponent til login.
Når brugeren klikker, kaldes funktionen btnclick -->
<div>
	<Button onclick={btnclick}>Login</Button> 
</div>