<script lang="ts">
	interface Props {
		variant?: 'default' | 'success' | 'warning' | 'error' | 'info';
		size?: 'sm' | 'md';
		children?: import('svelte').Snippet;
	}

	let {
		variant = 'default',
		size = 'md',
		children
	}: Props = $props();

	const baseStyles = 'inline-flex items-center font-medium uppercase tracking-wider';
	
	const variants = {
		default: 'bg-[var(--ofl-surface-elevated)] text-[var(--ofl-text-secondary)] border border-[var(--ofl-border)]',
		success: 'bg-[var(--ofl-success)]/10 text-[var(--ofl-success)] border border-[var(--ofl-success)]/30',
		warning: 'bg-[var(--ofl-warning)]/10 text-[var(--ofl-warning)] border border-[var(--ofl-warning)]/30',
		error: 'bg-[var(--ofl-error)]/10 text-[var(--ofl-error)] border border-[var(--ofl-error)]/30',
		info: 'bg-[var(--ofl-accent)]/10 text-[var(--ofl-accent)] border border-[var(--ofl-accent)]/30'
	};
	
	const sizes = {
		sm: 'px-2 py-0.5 text-[10px]',
		md: 'px-3 py-1 text-xs'
	};
</script>

<span class="{baseStyles} {variants[variant]} {sizes[size]} rounded">
	{@render children?.()}
</span>
