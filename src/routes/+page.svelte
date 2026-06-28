<script>
	import Window from '$lib/components/Window.svelte';
	import { onMount } from 'svelte';

	import userIcon from '$lib/assets/user.png';
	import catIcon from '$lib/assets/cat.png';
	import archiveIcon from '$lib/assets/archive.png';

	import rusty from '$lib/assets/rusty-rect.avif';
	import chonky from '$lib/assets/chonke.avif';

	import portfoliosImg from '$lib/assets/portfolios.avif';
	import bulktypstImg from '$lib/assets/bulktypst.avif';
	import cevetImg from '$lib/assets/cevet.avif';

	import rustLogo from '$lib/assets/rust-logo.avif';
	import goLogo from '$lib/assets/go-logo.avif';
	import svelteLogo from '$lib/assets/svelte-logo.avif';

	let portfolioHidden = $state(true);
	let kittyHidden = $state(true);
	let projectsHidden = $state(true);

	let time = $state(new Date());

	onMount(() => {
		const interval = setInterval(() => {
			time = new Date();
		}, 1000);

		return () => {
			clearInterval(interval);
		};
	});
</script>

<div id="wrapper">
	<div id="bg"></div>
	<div id="top-clock">
		<span id="clock"
			>{time.getDate() +
				'/' +
				(time.getMonth() + 1) +
				'/' +
				time.getFullYear() +
				' ' +
				time.getHours() +
				':' +
				time.getMinutes()}</span
		>
	</div>
	<div id="taskbar">
		<div id="bar">
			<button
				class="bar-btn"
				onclick={() => {
					portfolioHidden = !portfolioHidden;
				}}><img src={userIcon} alt="" class="bar-icon" /></button
			>
			<button
				class="bar-btn"
				onclick={() => {
					kittyHidden = !kittyHidden;
				}}><img src={catIcon} alt="" class="bar-icon" /></button
			>
			<button
				class="bar-btn"
				onclick={() => {
					projectsHidden = !projectsHidden;
				}}><img src={archiveIcon} alt="" class="bar-icon" /></button
			>
		</div>
	</div>
	{#if !portfolioHidden}
		<Window bind:hidden={portfolioHidden} title="Portfolio"
			><div id="portfolio-wrapper">
				<img src={userIcon} alt="Icon" id="icon" />
				<h2>Ciao! I'm Giacomo</h2>
				<p>An italian 13yo building stuff for fun</p>
				<div id="skills">
					<img src={svelteLogo} alt="Svelte" id="svelte" /><img src={rustLogo} alt="Rust" /><img
						src={goLogo}
						alt="Golang"
					/>
				</div>
			</div></Window
		>
	{/if}
	{#if !kittyHidden}
		<Window bind:hidden={kittyHidden} title="My kittys :3" width={512}
			><img
				src={rusty}
				alt=""
				style="width: 512px; height: auto; display: flex; user-select: none;"
			/><img
				src={chonky}
				alt=""
				style="width: 512px; height: auto; display: flex; user-select: none;"
			/></Window
		>
	{/if}
	{#if !projectsHidden}
		<Window bind:hidden={projectsHidden} title="My projects"
			><div id="projects-wrapper">
				<h1>My projects</h1>
				<div id="projects">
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
</div>

<style lang="scss">
	@font-face {
		font-family: 'Satoshi';
		font-display: swap;
		src: url('/Satoshi-Variable.woff2');
	}

	#wrapper {
		width: 100vw;
		height: 100vh;
		color: #fff;
		font-family: 'Satoshi';

		#bg {
			width: 100%;
			height: 100%;
			background-color: #121212;
			position: absolute;
			top: 0;
			left: 0;
			z-index: -1;

			&::after {
				content: 'PortfoliOS';
				font-size: 64pt;
				color: #242424;
				height: 90%;
				display: flex;
				align-items: center;
				justify-content: center;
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

					.bar-icon {
						width: 32px;
						height: auto;
					}
				}
			}
		}

		#portfolio-wrapper {
			display: flex;
			flex-direction: column;
			align-items: center;
			margin: 1rem 0;

			#icon {
				background-color: #242424;
				width: 48px;
				height: 48px;
                padding: 0.4rem;
                border-radius: 100px;
			}

            h2 {
                margin-bottom: 0;
            }

            #skills {
                width: 50%;
                display: flex;
                justify-content: space-around;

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

				.project {
					border: 1px solid #323232;
					border-radius: 10px;
					display: flex;
					flex-direction: column;
					align-items: center;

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
	}
</style>
