<script lang="ts">
	import { fly } from 'svelte/transition';

	let { width = 400, hidden = $bindable(false), title, children } = $props();

	let initialX = $state(0);
	let x = $state(200);
	let initialY = $state(0);
	let y = $state(200);
	let isDragging = $state(false);
	let windowElement: Element;

	function drag(event: any) {
		if (!isDragging) return;
		x = event.clientX - initialX;
		y = event.clientY - initialY;
	}

	function stopDrag() {
		isDragging = false;
		window.removeEventListener('pointermove', drag);
		window.removeEventListener('pointerup', stopDrag);
	}
</script>

<div
	class="window"
	style:transform={`translate(${x}px, ${y}px)`}
	style={`width: ${width}px;`}
	bind:this={windowElement}
	transition:fly={{ duration: 200, y: 20 }}
>
	<div
		class="top-bar"
		onpointerdown={(e) => {
			isDragging = true;
			initialX = e.clientX - x;
			initialY = e.clientY - y;
			window.addEventListener('pointermove', drag);
			window.addEventListener('pointerup', stopDrag);
		}}
		role="dialog"
		tabindex="0"
	>
		<div class="btns-wrapper">
			<button
				class="btn"
				onclick={() => {
					hidden = true;
				}}
				title="close"
			></button>
			<div class="btn"></div>
			<div class="btn"></div>
		</div>
		<span>{title}</span>
	</div>
	<div class="content">
		{@render children()}
	</div>
</div>

<style lang="scss">
	.window {
		position: absolute;
		border: 1px solid #323232;
		border-radius: 12px;
		overflow: hidden;
		background-color: #121212;
        height: max-content;

		.top-bar {
			width: 100%;
			padding: 0.4rem;
			border-bottom: 1px solid #323232;
			display: flex;
			justify-content: space-between;
			align-items: center;

			.btns-wrapper {
				display: flex;
				gap: 0.4rem;

				.btn {
					width: 12px;
					height: 12px;
					background-color: #242424;
					border-radius: 100px;
					transition: 0.2s;
					border: none;

					&:hover {
						background-color: #363636;
						cursor: pointer;
					}
				}
			}

			span {
				font-size: 8pt;
				margin-right: 1rem;
			}
		}
	}
</style>
