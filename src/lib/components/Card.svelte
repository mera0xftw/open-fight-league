<script lang="ts">
	interface Props {
		variant?: 'default' | 'elevated' | 'bordered';
		padding?: 'sm' | 'md' | 'lg';
		children?: import('svelte').Snippet;
		header?: import('svelte').Snippet;
		footer?: import('svelte').Snippet;
	}

	let {
		variant = 'default',
		padding = 'md',
		children,
		header,
		footer
	}: Props = $props();

	const baseStyles = 'bg-[var(--ofl-surface)] rounded-lg overflow-hidden';
	
	const variants = {
		default: '',
		elevated: 'shadow-[0_4px_12px_rgba(0,0,0,0.4)]',
		bordered: 'border border-[var(--ofl-border)]'
	};
	
	const paddings = {
		sm: 'p-4',
		md: 'p-6',
		lg: 'p-8'
	};
</script>

<div class="{baseStyles} {variants[variant]}">
	{#if header}
		<div class="border-b border-[var(--ofl-border)] {paddings[padding]}">
			{@render header()}
		</div>
	{/if}
	<div class="{paddings[padding]}">
		{@render children?.()}
	</div>
	{#if footer}
		<div class="border-t border-[var(--ofl-border)] {paddings[padding]}">
			{@render footer()}
		</div>
	{/if}
</div>
