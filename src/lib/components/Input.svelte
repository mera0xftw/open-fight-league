<script lang="ts">
	interface Props {
		type?: 'text' | 'password' | 'email' | 'number';
		placeholder?: string;
		value?: string;
		disabled?: boolean;
		error?: boolean;
		label?: string;
	}

	let {
		type = 'text',
		placeholder = '',
		value = $bindable(''),
		disabled = false,
		error = false,
		label
	}: Props = $props();
</script>

<div class="w-full">
	{#if label}
		<label class="block mb-2 text-sm font-medium text-[var(--ofl-text-secondary)] uppercase tracking-wider">
			{label}
		</label>
	{/if}
	<input
		{type}
		{placeholder}
		bind:value
		{disabled}
		class="w-full px-4 py-3 bg-[var(--ofl-surface)] border-2 rounded-lg text-[var(--ofl-text-primary)] placeholder-[var(--ofl-text-muted)] transition-all duration-200 outline-none
			border-[var(--ofl-border)] focus:border-[var(--ofl-accent)] focus:shadow-[0_0_0_3px_var(--ofl-accent-glow)]
			{disabled ? 'opacity-50 cursor-not-allowed' : ''}
			{error ? 'border-[var(--ofl-error)]' : ''}"
	/>
</div>
