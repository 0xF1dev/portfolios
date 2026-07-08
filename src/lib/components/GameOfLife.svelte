<script lang="ts">
	import { onMount } from 'svelte';

	const width = 50;
	const height = 50;
	let grid = new Uint8Array(width * height);
	let canvas: HTMLCanvasElement | undefined = $state();
	let imgData: ImageData;
	let buffer: Uint32Array;
	let ctx: CanvasRenderingContext2D;

	let timer: ReturnType<typeof setInterval> | null = null;

	const offsets = [-width - 1, -width, -width + 1, -1, 1, width - 1, width, width + 1];

	onMount(() => {
		if (!canvas) return;

		const context = canvas.getContext('2d');
		if (!context) {
			throw 'COULD NOT GET CONTEXT';
		}
		ctx = context;

		imgData = ctx.createImageData(width, height);
		buffer = new Uint32Array(imgData.data.buffer);

		regenerate();
		draw();
	});

	function draw() {
		if (!buffer || !ctx || !imgData) return;

		for (let i = 0; i < grid.length; i++) {
			buffer[i] = grid[i] === 1 ? 0xffffffff : 0xff111111;
		}

		ctx?.putImageData(imgData, 0, 0);
	}

	function regenerate() {
		for (let i = 0; i < grid.length; i++) {
			if (Math.random() <= 0.2) {
				grid[i] = 1;
			} else {
				grid[i] = 0;
			}
		}
	}

	function getIndexCoords(index: number) {
		const x = index % width;
		const y = Math.floor(index / width);
		return { x, y };
	}

	async function next() {
		let nextGrid = new Uint8Array(width * height);

		for (let i = 0; i < grid.length; i++) {
			let aliveNeighbors = 0;
			let { x, y } = getIndexCoords(i);

			let isTopEdge = y === 0;
			let isLeftEdge = x === 0;
			let isBottomEdge = y === height - 1;
			let isRightEdge = x === height - 1;

			for (let loop = 0; loop < offsets.length; loop++) {
				if (isLeftEdge && (loop === 0 || loop === 3 || loop === 5)) continue;
				if (isRightEdge && (loop === 2 || loop === 4 || loop === 7)) continue;
				if (isTopEdge && loop <= 2) continue;
				if (isBottomEdge && loop >= 5) continue;

				const neighbor = i + offsets[loop];

				if (grid[neighbor] === 1) aliveNeighbors += 1;
			}

			if (aliveNeighbors === 3) {
				nextGrid[i] = 1;
			} else if (aliveNeighbors === 2 && grid[i] === 1) {
				nextGrid[i] = 1;
			} else {
				nextGrid[i] = 0;
			}
		}

		grid = nextGrid;
	}

	function startLoop() {
		if (timer !== null) return;

		timer = setInterval(() => {
			next();
			draw();
		}, 50);
	}

	function stopLoop() {
		if (timer !== null) {
			clearInterval(timer);
			timer = null;
		}
	}
</script>

<div id="wrapper">
	<canvas id="canvas" width="50" height="50" bind:this={canvas}></canvas>
	<div id="actions">
		<button
			onclick={() => {
				regenerate();
				draw();
			}}
			aria-label="Regenerate"
			><svg
				xmlns="http://www.w3.org/2000/svg"
				width="24"
				height="24"
				viewBox="0 0 24 24"
				fill="none"
				stroke="#fff"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="icon icon-tabler icons-tabler-outline icon-tabler-rotate"
				><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
					d="M19.95 11a8 8 0 1 0 -.5 4m.5 5v-5h-5"
				/></svg
			></button
		>
		<button onclick={startLoop} aria-label="Start"
			><svg
				xmlns="http://www.w3.org/2000/svg"
				width="24"
				height="24"
				viewBox="0 0 24 24"
				fill="#fff"
				class="icon icon-tabler icons-tabler-filled icon-tabler-player-play"
				><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
					d="M6 4v16a1 1 0 0 0 1.524 .852l13 -8a1 1 0 0 0 0 -1.704l-13 -8a1 1 0 0 0 -1.524 .852z"
				/></svg
			></button
		>
		<button onclick={stopLoop} aria-label="Stop"
			><svg
				xmlns="http://www.w3.org/2000/svg"
				width="24"
				height="24"
				viewBox="0 0 24 24"
				fill="#fff"
				class="icon icon-tabler icons-tabler-filled icon-tabler-player-stop"
				><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
					d="M17 4h-10a3 3 0 0 0 -3 3v10a3 3 0 0 0 3 3h10a3 3 0 0 0 3 -3v-10a3 3 0 0 0 -3 -3z"
				/></svg
			></button
		>
	</div>
</div>

<style>
	#wrapper {
		width: 100%;
		display: flex;
		flex-direction: column;
		align-items: center;
		padding-top: 2rem;
	}

	#actions {
		display: grid;
		grid-template-columns: 1fr 1fr 1fr;
		gap: 2rem;
	}

	button {
		width: 40px;
		height: 40px;
		background-color: transparent;
		border: none;
		border-radius: 24px;
		cursor: pointer;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	button:hover {
		background-color: #242424;
	}

	canvas {
		width: 500px;
		height: 500px;
		image-rendering: pixelated;
		border-bottom: 1px solid #242424;
		padding-bottom: 1.5rem;
		margin-bottom: 1rem;
	}
</style>
