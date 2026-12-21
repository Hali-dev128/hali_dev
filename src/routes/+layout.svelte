<script>
	import Navbar from '$lib/components/Navbar.svelte';
  import './layout.css';

  let { children } = $props();
</script>

<Navbar/>

{@render children()}