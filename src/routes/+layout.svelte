<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>PortfoliOS | 0xF1</title>
</svelte:head>

{@render children()}

<style>
	:global(body) {
		margin: 0;
		max-width: 100vw;
		max-height: 100vh;
		overflow: hidden;
	}
</style>
