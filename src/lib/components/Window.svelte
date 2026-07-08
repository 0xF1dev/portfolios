<script lang="ts">
	import { fly } from 'svelte/transition';

	let { width = 400, height = 400, hidden = $bindable(false), title, disableMaximize = false, children } = $props();

	let initialX = $state(0);
	let x = $state(200);
	let initialY = $state(0);
	let y = $state(70);
	let isDragging = $state(false);
	let isMaximized = $state(false);
	let isNotMaximized = $state(false); // for the demaximize animation

	function drag(event: any) {
		if (!isDragging) return;
		isDragging = true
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
	class:maximized={isMaximized}
	class:unmaximized={isNotMaximized}
	class:dragging={isDragging}
	style:transform={`translate(${x}px, ${y}px)`}
	style={`--width: ${width}px; --height: ${height}px;`}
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
			<button
				class="btn"
				onclick={() => {
					hidden = true;
				}}
				title="minimize"
			></button>
			<button
				class="btn"
				onclick={() => {
					isMaximized = !isMaximized;
					isNotMaximized = !isMaximized;
					console.log(isMaximized, isNotMaximized);
				}}
				disabled={disableMaximize}
				title="maximize"
			></button>
		</div>
		<span>{title}</span>
	</div>
	<div class="content">
		{@render children()}
	</div>
</div>

<style lang="scss">
	@keyframes maximize {
		from {
		}
		to {
			width: 100vw;
			height: 100vh;
			transform: translate(0, 0);
			border-radius: 0;
		}
	}

	@keyframes unmaximize {
		from {
			width: 100vw;
			height: 100vh;
			transform: translate(0, 0);
			border-radius: 0;
		}
		to {
		}
	}

	.window {
		position: absolute;
		border: 1px solid #323232;
		border-radius: 12px;
		overflow: hidden;
		background-color: #121212;
		height: var(--height);
		width: var(--width);
		box-shadow: 0px 0px 24px #080808;
		transition: opacity 0.2s;

		&.dragging {
			opacity: 0.6;
		}

		&.maximized {
			animation: maximize 0.2s forwards ease-in-out;
			z-index: 99;
		}

		&.unmaximized {
			animation: unmaximize 0.2s forwards ease-in-out;
		}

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

					&:hover:not(:disabled) {
						background-color: #363636;
						cursor: pointer;
					}

					&:disabled {
						opacity: 0.3;
					}
				}
			}

			span {
				font-size: 8pt;
				margin-right: 1rem;
			}
		}

		.content {
			height: 100%;
			overflow-y: scroll;
		}
	}
</style>
