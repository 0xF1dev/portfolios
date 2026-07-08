<script lang="ts">
	import { fly } from 'svelte/transition';

	let selectedDifficulty = $state('easy');

	let width = $derived(selectedDifficulty === 'easy' ? 9 : 16);
	let height = $derived(selectedDifficulty === 'easy' ? 9 : 16);
	let mines = $derived(selectedDifficulty === 'easy' ? 10 : 40);

	interface Cell {
		index: number;
		surroundingMines: number;
		isMine: boolean;
		isFlagged: boolean;
		isRevealed: boolean;
	}

	function createEmptyGrid(w: number, h: number) {
		return Array.from({ length: height }, (_, rowIndex) =>
			Array.from({ length: width }, (_, colIndex) => ({
				index: rowIndex * height + colIndex,
				surroundingMines: 0,
				isMine: false,
				isFlagged: false,
				isRevealed: false
			}))
		);
	}

	let grid: Cell[][] = $state(createEmptyGrid(9, 9));

	$effect(() => {
		grid = createEmptyGrid(width, height);
	});

	let gameStarted = $state(false);

	// let solvedCells = $state(0);
	let gameOver = $state(false);

	let solvedCells = $derived.by(() => {
		let count = 0;
		grid.forEach((row) => {
			row.forEach((cell) => {
				if ((cell.isFlagged && cell.isMine) || (cell.isRevealed && !cell.isMine)) {
					count += 1;
				}
			});
		});
		return count;
	});

	// $effect(() => {
	// 	grid.forEach((row) => {
	// 		row.forEach((cell) => {
	// 			if ((cell.isFlagged && cell.isMine) || (cell.isRevealed && !cell.isMine)) {
	// 				solvedCells+=1
	// 			}
	// 		})
	// 	})
	// })

	function getCoordsFromIndex(index: number) {
		return { x: index % height, y: Math.floor(index / height) };
	}

	function getIndexFromCoords(x: number, y: number) {
		return y * height + x;
	}

	function getNeighboringItems(x: number, y: number) {
		let neighbors: {
			index: number;
			surroundingMines: number;
			isMine: boolean;
			isFlagged: boolean;
			isRevealed: boolean;
		}[] = [];

		if (y !== 0 && x !== 0) {
			neighbors.push(grid[y - 1][x - 1]); // upper-left
		}
		if (y !== 0) {
			neighbors.push(grid[y - 1][x]); // upper
		}
		if (y !== 0 && x !== width - 1) {
			neighbors.push(grid[y - 1][x + 1]); // upper-right
		}
		if (x !== 0) {
			neighbors.push(grid[y][x - 1]); // left
		}
		if (x !== width - 1) {
			neighbors.push(grid[y][x + 1]); // right
		}
		if (x !== 0 && y !== height - 1) {
			neighbors.push(grid[y + 1][x - 1]); // bottom-left
		}
		if (y !== height - 1) {
			neighbors.push(grid[y + 1][x]); // bottom
		}
		if (x !== width - 1 && y !== height - 1) {
			neighbors.push(grid[y + 1][x + 1]); // bottom-right
		}

		// console.log(neighbors)
		return neighbors;
	}

	function init(clickedIndex: number) {
		let clickedIndexCoords = getCoordsFromIndex(clickedIndex);
		let minesToPlace = mines;
		let neighboringIndexes: number[] = getNeighboringItems(
			clickedIndexCoords.x,
			clickedIndexCoords.y
		).map((item) => item.index);

		for (let i = 0; i < minesToPlace; i++) {
			let randIndex = Math.floor(Math.random() * (width * height));
			let randIndexCoords = getCoordsFromIndex(randIndex);

			if (
				grid[randIndexCoords.y][randIndexCoords.x].isMine === false &&
				randIndex !== clickedIndex &&
				!neighboringIndexes.includes(randIndex)
			) {
				grid[randIndexCoords.y][randIndexCoords.x].isMine = true;
			} else {
				minesToPlace += 1;
			}
		}

		for (let y = 0; y < grid.length; y++) {
			for (let x = 0; x < grid[y].length; x++) {
				getNeighboringItems(x, y).forEach((neighbor) => {
					if (neighbor.isMine) grid[y][x].surroundingMines += 1;
				});
			}
		}

		gameStarted = true;
	}

	function handleClick(x: number, y: number) {
		if (!gameStarted) {
			init(getIndexFromCoords(x, y));
			grid[y][x].isRevealed = true;
			// solvedCells += 1;
			getNeighboringItems(x, y).forEach((item) => {
				const coords = getCoordsFromIndex(item.index);
				handleClick(coords.x, coords.y);
			});
		} else if (!gameOver && solvedCells !== width * height) {
			if (grid[y][x].isRevealed || grid[y][x].isFlagged) {
				return;
			}
			grid[y][x].isRevealed = true;
			if (grid[y][x].isMine) {
				gameOver = true;
				return;
			} else if (grid[y][x].surroundingMines === 0) {
				getNeighboringItems(x, y).forEach((item) => {
					const coords = getCoordsFromIndex(item.index);
					handleClick(coords.x, coords.y);
				});
			}
			// solvedCells += 1;
		}
	}

	function handleFlag(e: MouseEvent, x: number, y: number) {
		e.preventDefault();

		if (gameStarted && !gameOver && solvedCells !== width * height && !grid[y][x].isRevealed) {
			grid[y][x].isFlagged = !grid[y][x].isFlagged;
			// if (!grid[y][x].isFlagged) {
			// 	solvedCells -= 1;
			// } else if (grid[y][x].isMine) {
			// 	solvedCells += 1;
			// }
		}
	}
</script>

<div id="wrapper">
	<div id="top-info">
		<div id="data">
			<span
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
					class="icon icon-tabler icons-tabler-outline icon-tabler-grid-dots"
					><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
						d="M4 5a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
					/><path d="M11 5a1 1 0 1 0 2 0a1 1 0 1 0 -2 0" /><path
						d="M18 5a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
					/><path d="M4 12a1 1 0 1 0 2 0a1 1 0 1 0 -2 0" /><path
						d="M11 12a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
					/><path d="M18 12a1 1 0 1 0 2 0a1 1 0 1 0 -2 0" /><path
						d="M4 19a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
					/><path d="M11 19a1 1 0 1 0 2 0a1 1 0 1 0 -2 0" /><path
						d="M18 19a1 1 0 1 0 2 0a1 1 0 1 0 -2 0"
					/></svg
				>
				{width}x{height} grid</span
			>
			<span>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="24"
					height="24"
					viewBox="0 0 24 24"
					fill="#fff"
					class="icon icon-tabler icons-tabler-filled icon-tabler-bomb"
					><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
						d="M14.499 3.996a2.2 2.2 0 0 1 1.556 .645l3.302 3.301a2.2 2.2 0 0 1 0 3.113l-.567 .567l.043 .192a8.5 8.5 0 0 1 -3.732 8.83l-.23 .144a8.5 8.5 0 1 1 -2.687 -15.623l.192 .042l.567 -.566a2.2 2.2 0 0 1 1.362 -.636zm-4.499 5.004a4 4 0 0 0 -4 4a1 1 0 0 0 2 0a2 2 0 0 1 2 -2a1 1 0 0 0 0 -2z"
					/><path
						d="M21 2a1 1 0 0 1 .117 1.993l-.117 .007h-1c0 .83 -.302 1.629 -.846 2.25l-.154 .163l-1.293 1.293a1 1 0 0 1 -1.497 -1.32l.083 -.094l1.293 -1.292c.232 -.232 .375 -.537 .407 -.86l.007 -.14a2 2 0 0 1 1.85 -1.995l.15 -.005h1z"
					/></svg
				>
				{mines} mines
			</span>
			<button
				id="retry-btn"
				aria-label="Retry"
				onclick={() => {
					grid = createEmptyGrid(width, height);

					gameStarted = false;

					gameOver = false;
				}}
			>
				<svg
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
				>
			</button>
		</div>

		<select
			name="difficulty"
			id=""
			bind:value={selectedDifficulty}
			onchange={() => {
				gameStarted = false;
				gameOver = false;
			}}
		>
			<option value="easy" selected>Easy</option>
			<option value="intermediate">Intermediate</option>
		</select>
	</div>
	<div
		id="grid"
		style="--cols: {width}; --rows: {height};"
		class:intermediate={selectedDifficulty === 'intermediate'}
	>
		{#key mines}
			{#each grid as row, y}
				{#each row as cell, x}
					<div class="cell">
						<button
							onclick={() => {
								handleClick(x, y);
							}}
							oncontextmenu={(e) => {
								handleFlag(e, x, y);
							}}
							class:revealed={cell.isRevealed}
							class:flagged={cell.isFlagged}
							class:mine={cell.isMine}
						>
							{#if cell.isRevealed}
								{#if cell.isMine}
									<svg
										xmlns="http://www.w3.org/2000/svg"
										width="24"
										height="24"
										viewBox="0 0 24 24"
										fill="#161616"
										class="icon icon-tabler icons-tabler-filled icon-tabler-bomb"
										><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
											d="M14.499 3.996a2.2 2.2 0 0 1 1.556 .645l3.302 3.301a2.2 2.2 0 0 1 0 3.113l-.567 .567l.043 .192a8.5 8.5 0 0 1 -3.732 8.83l-.23 .144a8.5 8.5 0 1 1 -2.687 -15.623l.192 .042l.567 -.566a2.2 2.2 0 0 1 1.362 -.636zm-4.499 5.004a4 4 0 0 0 -4 4a1 1 0 0 0 2 0a2 2 0 0 1 2 -2a1 1 0 0 0 0 -2z"
										/><path
											d="M21 2a1 1 0 0 1 .117 1.993l-.117 .007h-1c0 .83 -.302 1.629 -.846 2.25l-.154 .163l-1.293 1.293a1 1 0 0 1 -1.497 -1.32l.083 -.094l1.293 -1.292c.232 -.232 .375 -.537 .407 -.86l.007 -.14a2 2 0 0 1 1.85 -1.995l.15 -.005h1z"
										/></svg
									>
								{:else}
									{cell.surroundingMines > 0 ? cell.surroundingMines : ''}
								{/if}
							{:else if cell.isFlagged}
								<svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="#161616"
									class="icon icon-tabler icons-tabler-filled icon-tabler-flag"
									><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path
										d="M4 5a1 1 0 0 1 .3 -.714a6 6 0 0 1 8.213 -.176l.351 .328a4 4 0 0 0 5.272 0l.249 -.227c.61 -.483 1.527 -.097 1.61 .676l.005 .113v9a1 1 0 0 1 -.3 .714a6 6 0 0 1 -8.213 .176l-.351 -.328a4 4 0 0 0 -5.136 -.114v6.552a1 1 0 0 1 -1.993 .117l-.007 -.117v-16z"
									/></svg
								>
							{/if}
						</button>
					</div>
				{/each}
			{/each}
		{/key}
	</div>
	<div id="msg-wrapper">
		{#if solvedCells === (width * height)}
			<h1 id="msg" transition:fly={{ duration: 200, y: 20 }}>You won!</h1>
		{:else if gameOver}
			<h1 id="msg" transition:fly={{ duration: 200, y: 20 }}>You lost!</h1>
		{/if}
	</div>
</div>

<style lang="scss">
	#wrapper {
		display: flex;
		flex-direction: column;
		align-items: center;
		color: #fff;

		#top-info {
			margin-bottom: 1rem;
			display: flex;
			justify-content: space-between;
			width: 100%;

			#data {
				display: flex;
				gap: 2rem;

				span {
					display: flex;
					align-items: center;
					gap: 0.5rem;
				}

				button {
					background-color: transparent;
					border: none;
					border-radius: 24px;
					width: 36px;
					height: 36px;
					cursor: pointer;
					display: flex;
					align-items: center;
					justify-content: center;
					transition: 0.2s;

					&:hover {
						background-color: #242424;
					}
				}
			}

			select {
				background-color: #121212;
				padding: 3px 9px;
				border: 1px solid #242424;
				border-radius: 24px;
				color: #fff;
			}
		}

		#msg-wrapper {
			height: 7rem;

			#msg {
				color: #fff;
			}
		}

		#grid {
			display: grid;
			grid-template-columns: repeat(var(--cols), 50px);
			grid-template-rows: repeat(var(--rows), 50px);
			gap: 4px;

			&.intermediate {
				grid-template-columns: repeat(var(--cols), 30px);
				grid-template-rows: repeat(var(--rows), 30px);
				gap: 2px;

				.cell {
					width: 30px;
					height: 30px;

					button {
						font-size: medium;
					}
				}
			}

			.cell {
				width: 50px;
				height: 50px;
				display: flex;
				justify-content: center;
				align-items: center;

				button {
					width: 100%;
					height: 100%;
					border: none;
					border-radius: 4px;
					background-color: #090909;
					color: #fff;
					font-size: large;
					display: flex;
					justify-content: center;
					align-items: center;
					transition: 0.2s;

					&.revealed {
						background-color: #161616;

						&.mine {
							background-color: #c05959;
						}
					}

					&.flagged {
						background-color: #242424;
					}
				}
			}
		}
	}
</style>
