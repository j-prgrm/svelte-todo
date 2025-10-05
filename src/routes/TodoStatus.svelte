<script lang="ts">
	interface todo {
		id: number;
		text: string;
		status: boolean;
	}
	export let todos: todo[];

	const todos_remaning = todos.filter((todo) => !todo.status).length;

	const todos_completed = todos.length - todos_remaning;
</script>

<div class="container my-2">
	<div class="row">
		<div class="col-4 px-0">
			<table class="table table-bordered">
				<tbody>
					<tr>
						<td class="fw-bold">Tasks Completed</td>
						<td class="text-success fw-bold">{todos_completed}</td>
					</tr>
					<tr>
						<td class="fw-bold">Tasks Pending</td>
						<td class="text-info fw-bold">{todos_remaning}</td>
					</tr>
				</tbody>
			</table>
		</div>
	</div>
</div>
