<script>
	import Window from '$lib/components/Window.svelte';
	import { onMount } from 'svelte';

	import rusty from '$lib/assets/rusty.avif';
	import chonky from '$lib/assets/chonke.avif';

	import aglangImg from '$lib/assets/aglang.avif';
	import portfoliosImg from '$lib/assets/portfolios.avif';
	import bulktypstImg from '$lib/assets/bulktypst.avif';
	import cevetImg from '$lib/assets/cevet.avif';

	import rustLogo from '$lib/assets/rust-logo.avif';
	import goLogo from '$lib/assets/go-logo.avif';
	import svelteLogo from '$lib/assets/svelte-logo.avif';
	import { fade, slide } from 'svelte/transition';
	import Minesweeper from '$lib/components/Minesweeper.svelte';
	import GameOfLife from '$lib/components/GameOfLife.svelte';

	let isPoweredOn = $state(true);
	let shuttingOff = $state(false);

	let promptReady = $state(false);
	let promptText = $state('');
	let promptOutput = $state(`PortfoliOS v1.0 -- type "help" to get a list of commands.\n\n`);
	let promptLocked = $state(false);

	let portfolioHidden = $state(false);
	let kittyHidden = $state(true);
	let projectsHidden = $state(true);
	let minesweeperHidden = $state(true);
	let golHidden = $state(true);
	let settingsHidden = $state(true);

	let background = $state('default');

	let time = $state(new Date());

	onMount(() => {
		const interval = setInterval(() => {
			time = new Date();
		}, 1000);

		return () => {
			clearInterval(interval);
		};
	});

	function poweroffEnvironment() {
		if (shuttingOff) return;
		shuttingOff = true;
		setTimeout(() => {
			isPoweredOn = false;
			portfolioHidden = false;
			kittyHidden = true;
			projectsHidden = true;
			minesweeperHidden = true;
			golHidden = true;
			settingsHidden = true;
		}, 800);
		setTimeout(() => {
			promptOutput = `PortfoliOS v1.0 -- type "help" to get a list of commands.\n\n`;
			promptReady = true;
			shuttingOff = false;
		}, 1200);
	}

	function submitCommand() {
		if (promptLocked) return;
		promptLocked = true;
		promptOutput += `$ ${promptText}\n`;
		const prompt = promptText;
		promptText = '';
		setTimeout(
			() => {
				switch (prompt) {
					case 'help':
						promptOutput += `PortfoliOS v1.0 commands:\n- help: show this message\n- clear: clear the terminal\n- fetch: show system info\n- start: start the PortfoliOS desktop environment\n`;
						break;

					case 'clear':
						promptOutput = '';
						break;

					case 'fetch':
						promptOutput += ` ,_     _\n |\\\\_,-~/\n / _  _ |    ,--.\n(  @  @ )   / ,-'\n \\  _T_/-._( (\n /         \`. \\\n|         _  \\ |\n \\ \\ ,  /      |\n  || |-_\\__   /\n ((_/\`(____,-'\n`;
						let osData = navigator.platform.split(' ');
						promptOutput += `-----------------\nOS: PortfoliOS v1.0\nHost: ${osData[0]}\nArchitecture: ${osData[1]}\n`;
						break;

					case 'start':
						promptOutput += `starting PortfoliOS desktop environment...`;
						setTimeout(() => {
							promptOutput = '';
						}, 2000);
						setTimeout(() => {
							isPoweredOn = true;
						}, 4000);
						break;

					default:
						promptOutput += `${prompt}: command not found.\n`;
						break;
				}
				promptLocked = false;
			},
			Math.floor(Math.random() * 1000)
		);
	}
</script>

{#if isPoweredOn}
	<div id="wrapper">
		<div id="black-bg"></div>
		{#if background === 'default'}
			<div id="bg" class="bg-element" transition:fade={{ duration: 200 }}>
				<div id="bg-glow"></div>
			</div>
		{:else if background === 'go'}
			<div id="go-bg" class="bg-element" transition:fade={{ duration: 200 }}>
				<img src={chonky} alt="" />
			</div>
		{:else if background === 'rust'}
			<div id="rust-bg" class="bg-element" transition:fade={{ duration: 200 }}>
				<img src={rusty} alt="" />
			</div>
		{/if}
		<div id="top-clock" in:slide={{ axis: 'y', duration: 200, delay: 300 }}>
			<span id="clock"
				>{String(time.getDate()).padStart(2, '0') +
					'/' +
					String(time.getMonth() + 1).padStart(2, '0') +
					'/' +
					time.getFullYear() +
					' ' +
					String(time.getHours()).padStart(2, '0') +
					':' +
					String(time.getMinutes()).padStart(2, '0')}</span
			>
		</div>
		<div id="taskbar" in:slide={{ axis: 'y', duration: 200, delay: 500 }}>
			<div id="bar">
				<button
					class="bar-btn"
					onclick={() => {
						portfolioHidden = !portfolioHidden;
					}}
					aria-label="Portfolio"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-user"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M8 7a4 4 0 1 0 8 0a4 4 0 0 0 -8 0"
						/><path d="M6 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /></svg
					></button
				>
				<button
					class="bar-btn"
					onclick={() => {
						kittyHidden = !kittyHidden;
					}}
					aria-label="my kittys"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-cat"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M20 3v10a8 8 0 1 1 -16 0v-10l3.432 3.432a7.963 7.963 0 0 1 4.568 -1.432c1.769 0 3.403 .574 4.728 1.546l3.272 -3.546"
						/><path d="M2 16h5l-4 4" /><path d="M22 16h-5l4 4" /><path
							d="M11 16a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
						/><path d="M9 11v.01" /><path d="M15 11v.01" /></svg
					></button
				>
				<button
					class="bar-btn"
					onclick={() => {
						projectsHidden = !projectsHidden;
					}}
					aria-label="My projects"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-archive"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M3 6a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2a2 2 0 0 1 -2 2h-14a2 2 0 0 1 -2 -2"
						/><path d="M5 8v10a2 2 0 0 0 2 2h10a2 2 0 0 0 2 -2v-10" /><path d="M10 12l4 0" /></svg
					></button
				>
				<button
					class="bar-btn"
					onclick={() => {
						minesweeperHidden = !minesweeperHidden;
					}}
					aria-label="Minesweeper"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-bomb"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M15.349 5.349l3.301 3.301a1.2 1.2 0 0 1 0 1.698l-.972 .972a7.5 7.5 0 1 1 -5 -5l.972 -.972a1.2 1.2 0 0 1 1.698 0l.001 .001"
						/><path d="M17 7l1.293 -1.293a2.414 2.414 0 0 0 .707 -1.707a1 1 0 0 1 1 -1h1" /><path
							d="M7 13a3 3 0 0 1 3 -3"
						/></svg
					></button
				>
				<button
					class="bar-btn"
					onclick={() => {
						golHidden = !golHidden;
					}}
					aria-label="Game of Life"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-chart-grid-dots"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M16 6a2 2 0 1 0 4 0a2 2 0 1 0 -4 0"
						/><path d="M4 12a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path
							d="M4 18a2 2 0 1 0 4 0a2 2 0 1 0 -4 0"
						/><path d="M16 18a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path d="M8 18h8" /><path
							d="M18 20v1"
						/><path d="M18 3v1" /><path d="M6 20v1" /><path d="M6 10v-7" /><path
							d="M12 3v18"
						/><path d="M18 8v8" /><path d="M8 12h13" /><path d="M21 6h-1" /><path
							d="M16 6h-13"
						/><path d="M3 12h1" /><path d="M20 18h1" /><path d="M3 18h1" /><path d="M6 14v2" /></svg
					></button
				>
				<button
					class="bar-btn"
					onclick={() => {
						settingsHidden = !settingsHidden;
					}}
					aria-label="Game of Life"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-settings"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M10.325 4.317c.426 -1.756 2.924 -1.756 3.35 0a1.724 1.724 0 0 0 2.573 1.066c1.543 -.94 3.31 .826 2.37 2.37a1.724 1.724 0 0 0 1.065 2.572c1.756 .426 1.756 2.924 0 3.35a1.724 1.724 0 0 0 -1.066 2.573c.94 1.543 -.826 3.31 -2.37 2.37a1.724 1.724 0 0 0 -2.572 1.065c-.426 1.756 -2.924 1.756 -3.35 0a1.724 1.724 0 0 0 -2.573 -1.066c-1.543 .94 -3.31 -.826 -2.37 -2.37a1.724 1.724 0 0 0 -1.065 -2.572c-1.756 -.426 -1.756 -2.924 0 -3.35a1.724 1.724 0 0 0 1.066 -2.573c-.94 -1.543 .826 -3.31 2.37 -2.37c1 .608 2.296 .07 2.572 -1.065"
						/><path d="M9 12a3 3 0 1 0 6 0a3 3 0 0 0 -6 0" /></svg
					></button
				>
				<button class="bar-btn" onclick={poweroffEnvironment} aria-label="Turn off environment"
					><svg
						xmlns="http://www.w3.org/2000/svg"
						width="32"
						height="32"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-power"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M7 6a7.75 7.75 0 1 0 10 0"
						/><path d="M12 4l0 8" /></svg
					></button
				>
			</div>
		</div>
		{#if !portfolioHidden}
			<Window bind:hidden={portfolioHidden} title="Portfolio" height={335} disableMaximize={true}
				><div id="portfolio-wrapper">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="48"
						height="48"
						viewBox="0 0 24 24"
						fill="none"
						stroke="#fff"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="icon icon-tabler icons-tabler-outline icon-tabler-user"
						id="icon"
						><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
							d="M8 7a4 4 0 1 0 8 0a4 4 0 0 0 -8 0"
						/><path d="M6 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /></svg
					>
					<h2>Ciao! I'm Giacomo</h2>
					<p>An italian 13yo building stuff for fun</p>
					<div id="skills">
						<img src={svelteLogo} alt="Svelte" id="svelte" /><img src={rustLogo} alt="Rust" /><img
							src={goLogo}
							alt="Golang"
						/>
					</div>
				</div>
				<a href="mailto:contact@0xf1.dev" id="mail">contact@0xf1.dev</a>
				<a href="mailto:0xf1dev@proton.me" id="mail">0xf1dev@proton.me</a>
			</Window>
		{/if}
		{#if !kittyHidden}
			<Window bind:hidden={kittyHidden} title="My kittys :3" width={512} height={684}
				><div
					style="height: 100%; width: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center;"
				>
					<img
						src={rusty}
						alt=""
						style="width: 512px; height: auto; display: flex; user-select: none;"
					/><img
						src={chonky}
						alt=""
						style="width: 512px; height: auto; display: flex; user-select: none;"
					/>
				</div></Window
			>
		{/if}
		{#if !projectsHidden}
			<Window bind:hidden={projectsHidden} title="My projects" width={600} height={600}
				><div id="projects-wrapper">
					<h1>My projects</h1>
					<div id="projects">
						<div class="project">
							<img src={aglangImg} alt="" />
							<a href="https://stardance.hackclub.com/projects/30366">Aglang</a>
							<p>A basic esoteric language made to be similar to Assembly.</p>
						</div>
						<div class="project">
							<img src={portfoliosImg} alt="" />
							<a href="https://stardance.hackclub.com/projects/27436">PortfoliOS</a>
							<p>The website you're on right now.</p>
						</div>
						<div class="project">
							<img src={bulktypstImg} alt="" />
							<a href="https://stardance.hackclub.com/projects/26734">Bulktypst</a>
							<p>A simple CLI that renders a Typst template in bulk from data in a CSV file.</p>
						</div>
						<div class="project">
							<img src={cevetImg} alt="" />
							<a href="/#">Cogito Ergo Vet</a>
							<p>Website for an italian vet webinar agency. (currently in dev)</p>
						</div>
						<p>And many more private (and better) projects!</p>
					</div>
				</div></Window
			>
		{/if}
		{#if !minesweeperHidden}
			<Window bind:hidden={minesweeperHidden} title="Minesweeper" width={600} height={700}>
				<div id="minesweeper-wrapper">
					<Minesweeper></Minesweeper>
				</div>
			</Window>
		{/if}
		{#if !golHidden}
			<Window bind:hidden={golHidden} title="Game of Life" width={600} height={700}>
				<div id="gol-wrapper">
					<GameOfLife></GameOfLife>
				</div>
			</Window>
		{/if}
		{#if !settingsHidden}
			<Window bind:hidden={settingsHidden} title="Settings" width={600} height={300}>
				<div id="settings-wrapper">
					<div id="background-settings" class="section">
						<h2>Background</h2>
						<div id="btns">
							<button
								onclick={() => {
									background = 'default';
								}}
								class:selected={background === 'default'}>Default</button
							>
							<button
								onclick={() => {
									background = 'go';
								}}
								class:selected={background === 'go'}>Go</button
							>
							<button
								onclick={() => {
									background = 'rust';
								}}
								class:selected={background === 'rust'}>Rust</button
							>
						</div>
					</div>
				</div>
			</Window>
		{/if}
	</div>
{:else}
	<div id="terminal">
		{#if promptReady}
			<span id="output" bind:innerText={promptOutput} contenteditable="false"></span>
			<span id="input"
				>root@localhost#
				<div id="prompt">{promptText}</div>
				<div id="cursor"></div></span
			>
			<!-- svelte-ignore a11y_autofocus -->
			<input
				type="text"
				name=""
				id=""
				bind:value={promptText}
				onkeydown={(e) => {
					if (e.code === 'Enter') {
						submitCommand();
					}
				}}
				autofocus={true}
			/>
		{/if}
	</div>
{/if}

<style lang="scss">
	@font-face {
		font-family: 'Satoshi';
		font-display: swap;
		src: url('/Satoshi-Variable.woff2');
	}

	@font-face {
		font-family: 'Tabular';
		font-display: swap;
		src: url('/Tabular-Variable.woff2');
	}

	@keyframes cursorblink {
		50% {
			opacity: 0;
		}
	}

	#terminal {
		width: 100%;
		height: 100%;
		position: absolute;
		top: 0;
		left: 0;
		background-color: #000;
		color: #3b9d26;
		font-family: 'Tabular';
		font-weight: 600;
		padding: 1rem;

		input {
			background-color: transparent;
			outline: none;
			border: none;
			opacity: 0;
			position: absolute;
			top: 0;
			left: 0;
			width: 100%;
			height: 100%;
			cursor: default;
		}

		#output {
			white-space: pre;
		}

		#input {
			display: flex;
			margin-top: 0.5rem;

			#prompt {
				margin-left: 0.5rem;
			}

			#cursor {
				width: 0.5em;
				height: 1lh;
				background-color: #3b9d26;
				animation: cursorblink 1.5s step-end infinite;
			}
		}
	}

	#wrapper {
		width: 100vw;
		height: 100vh;
		color: #fff;
		font-family: 'Satoshi';
		user-select: none;

		#black-bg {
			position: absolute;
			z-index: -2;
			background-color: #000;
			width: 100%;
			height: 100%;
		}

		.bg-element {
			width: 100%;
			height: 100%;
			background-color: #121212;
			position: absolute;
			top: 0;
			left: 0;
			z-index: -1;
			display: flex;
			justify-content: center;
			align-items: center;
		}

		#go-bg,
		#rust-bg {
			img {
				width: 100%;
				height: 100%;
				filter: brightness(20%) blur(20px);
				object-fit: cover;
			}
		}

		#bg {
			#bg-glow {
				width: 40%;
				height: 20%;
				background: radial-gradient(#303030, #121212);
				border-radius: 100px;
				filter: blur(990px);
			}

			&::after {
				content: 'PortfoliOS';
				font-size: 64pt;
				color: #363636;
				text-shadow: 0px 0px 12px #000;
				display: flex;
				align-items: center;
				justify-content: center;
				position: absolute;
			}
		}

		#top-clock {
			pointer-events: none;
			width: 100%;
			display: flex;
			justify-content: center;
			margin-top: 1rem;
			position: absolute;
			top: 0;
			z-index: 999;

			#clock {
				width: 10%;
				text-align: center;
				padding: 0.5rem 1rem;
				background-color: #181818;
				border-radius: 100px;
				border: 1px solid #242424;
				user-select: none;
				box-shadow: 0px 0px 24px #080808;
			}
		}

		#taskbar {
			pointer-events: none;
			width: 100%;
			display: flex;
			justify-content: center;
			position: absolute;
			bottom: 0;
			z-index: 999;
			margin-bottom: 1rem;

			#bar {
				pointer-events: all;
				padding: 0.5rem;
				background-color: #181818;
				border-radius: 24px;
				border: 1px solid #242424;
				display: flex;
				gap: 0.5rem;
				box-shadow: 0px 0px 24px #080808;

				.bar-btn {
					border: none;
					background-color: #242424;
					border-radius: calc(24px - 0.5rem);
					width: 64px;
					height: 64px;
					transition: 0.2s;

					&:hover {
						cursor: pointer;
						background-color: #363636;
					}
				}
			}
		}

		#portfolio-wrapper {
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: center;
			padding-top: 1rem;

			#icon {
				background-color: #242424;
				padding: 0.4rem;
				border-radius: 100px;
			}

			h2 {
				margin-bottom: 0;
			}

			#skills {
				width: 50%;
				display: flex;
				gap: 2rem;
				justify-content: center;

				img {
					width: 32px;
					height: auto;
					object-fit: contain;
					filter: grayscale(100%);
					transition: 0.2s;

					&:hover {
						filter: none;
					}

					&#svelte {
						width: 24px;
					}
				}
			}
		}

		#projects-wrapper {
			display: flex;
			flex-direction: column;
			width: 100%;
			align-items: center;

			#projects {
				margin: 0.5rem;
				display: flex;
				flex-direction: column;
				align-items: center;
				gap: 0.5rem;
				margin-bottom: 1.5rem;

				.project {
					border: 1px solid #323232;
					border-radius: 10px;
					display: flex;
					flex-direction: column;
					align-items: center;
					width: 90%;

					img {
						margin-top: 0.5rem;
						width: 90%;
						border-bottom: 1px solid #323232;
					}

					a {
						text-decoration: none;
						color: #fff;
						font-size: 16pt;
						font-weight: 600;
						margin: 0.5rem 0 0.8rem 0;
					}

					p {
						margin-top: 0;
						text-align: center;
						padding: 0 0.5rem;
					}
				}
			}
		}

		#minesweeper-wrapper {
			width: 100%;
			height: 100%;
			display: flex;
			justify-content: center;
			align-items: center;
		}

		#gol-wrapper {
			width: 100%;
			height: 100%;
		}

		#settings-wrapper {
			padding: 0.5rem 2rem;

			#background-settings {
				#btns {
					display: flex;
					gap: 1rem;

					button {
						background-color: #242424;
						color: #fff;
						border: 1px solid #242424;
						padding: 0.5rem;
						width: 100px;
						border-radius: 12px;
						cursor: pointer;
						transition: 0.2s;

						&:hover {
							background-color: #303030;
						}

						&.selected {
							border: 1px solid #363636;
						}
					}
				}
			}
		}

		#mail {
			width: 100%;
			display: flex;
			justify-content: center;
			text-align: center;
			margin-top: 1rem;
			color: #fff;
		}
	}
</style>
