<script lang="ts">
	import TodoStatus from './TodoStatus.svelte';
	import { onMount } from 'svelte';
	import todos_json from '../fixtures/todos.json';

	interface todo {
		id: number;
		text: string;
		status: boolean;
	}

	let todos: todo[] = [];
	let filteredTodos: todo[] = [];
	let filterText: string = '';
	let filterBasedOnStatus: boolean | 'All' = 'All';
	let addTodo = false;
	let addTodoText = '';

	const loadTodos = () => {
		todos = todos_json;
	};

	const handleAddTodo = (event: KeyboardEvent) => {
		console.log('event key', event.key);
		if (event.key === 'Enter') {
			console.log('inside enter key if');
			const todo = {
				id: todos.length + 1,
				text: addTodoText,
				status: false
			};

			// svelte reactivity works on assignments instead of simple todos.push()
			todos = [...todos, todo];
			addTodo = false;
			addTodoText = '';
		}
	};

	onMount(() => {
		setTimeout(loadTodos, 1000);
	});

	$: {
		if (typeof filterBasedOnStatus === 'boolean') {
			filteredTodos = todos
				.filter((todo) => todo.status === filterBasedOnStatus)
				.filter((todo) => todo.text.toLowerCase().indexOf(filterText.toLowerCase()) > -1);
		} else {
			filteredTodos = todos.filter(
				(todo) => todo.text.toLowerCase().indexOf(filterText.toLowerCase()) > -1
			);
		}
	}
</script>

<svelte:head>
	<title>Todo App</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<section class="full-height container">
	<div class="d-flex flex-column justify-content-center">
		<h1 class="h4 text-center text-decoration-underline">Todo app using Svelte</h1>

		{#if !todos.length}
			<div class="text-center w-100">
				<div class="spinner-border spinner-border-sm" />
			</div>
		{:else}
			<!-- key directive will re-render the component -->
			{#key todos}
				<TodoStatus {todos} />
			{/key}
		{/if}

		{#if !todos.length}
			<div class="text-center w-100">
				<div class="spinner-border spinner-border-sm" />
			</div>
		{:else}
			<div class="input-group mt-2">
				<span class="input-group-text">Filter Status</span>
				<select class="form-select" bind:value={filterBasedOnStatus}>
					<option value={true}>Done</option>
					<option value={false}>Pending</option>
					<option value="All">All</option>
				</select>
			</div>
		{/if}

		{#if !todos.length}
			<div class="text-center w-100">
				<div class="spinner-border spinner-border-sm" />
			</div>
		{:else}
			<div class="d-flex my-3">
				<div class="input-group">
					<div class="input-group-text">Search</div>
					<input class="form-control" bind:value={filterText} />
				</div>

				<button
					class="btn btn-primary btn-sm ms-2"
					on:click={() => {
						addTodo = true;
					}}
				>
					{addTodo ? 'Adding Todo' : 'Add'}
				</button>
			</div>
		{/if}

		{#if !todos.length}
			<div class="text-center w-100">
				<div class="spinner-border spinner-border-sm" />
			</div>
		{:else}
			<ul class="list-group">
				{#each filteredTodos as todo}
					<li class="list-droup-item">
						<div class="input-group">
							<input class="form-control" bind:value={todo.text} />

							<span class="input-group-text">
								<div class="form-check">
									<input
										class="form-check-input"
										id="todo-status"
										type="checkbox"
										bind:checked={todo.status}
									/>
									<label class="form-check-label" for="todo-status">Mark done</label>
								</div>
							</span>
						</div>
					</li>
				{/each}
			</ul>
			{#if addTodo}
				<div class="input-group my-3">
					<input class="form-control" bind:value={addTodoText} on:keydown={handleAddTodo} />
					<div class="input-group-text">Press Enter</div>
				</div>
			{/if}
		{/if}
	</div>
</section>

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		/* align-items: center; */
		flex: 0.6;
	}

	/* .todo_inline {
		display: flex;
		justify-content: flex-start;
		align-items: center;
		flex-direction: row;
		gap: 5px;
	}

	.todo_list {
		list-style-type: none;
		padding: 0;
	} */

	ul {
		list-style-type: none;
	}

	.todo_text {
		border: 1px solid grey;
		border-radius: 5px;
		padding: 5px;
		margin: 5px;
		width: 80%;
	}

	.search_input {
		padding: 2px;
		margin-left: 5px;
		border: 1px solid grey;
		border-radius: 5px;
	}

	.search_flex {
		margin: 5px 0;
		display: flex;
		gap: 30px;
	}

	.filter_select {
		margin: 5px 0;
		padding: 2px;
	}

	.full-height {
		height: 100vh;
	}
</style>
