<script lang="ts">
	interface Props {
		variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
		size?: 'sm' | 'md' | 'lg';
		disabled?: boolean;
		fullWidth?: boolean;
		children?: import('svelte').Snippet;
		onclick?: () => void;
	}

	let { 
		variant = 'primary',
		size = 'md',
		disabled = false,
		fullWidth = false,
		children,
		onclick
	}: Props = $props();

	const baseStyles = 'inline-flex items-center justify-center font-medium transition-all duration-200 border-2 uppercase tracking-wider font-[var(--font-pixel)]';
	
	const variants = {
		primary: 'bg-[var(--ofl-accent)] text-[var(--ofl-bg)] border-[var(--ofl-accent)] hover:bg-[var(--ofl-text-primary)] hover:border-[var(--ofl-text-primary)] hover:shadow-[0_0_20px_var(--ofl-accent-glow)]',
		secondary: 'bg-transparent text-[var(--ofl-accent)] border-[var(--ofl-accent)] hover:bg-[var(--ofl-accent)] hover:text-[var(--ofl-bg)]',
		ghost: 'bg-transparent text-[var(--ofl-text-secondary)] border-transparent hover:text-[var(--ofl-text-primary)] hover:border-[var(--ofl-border)]',
		danger: 'bg-[var(--ofl-error)] text-white border-[var(--ofl-error)] hover:bg-[#ff6666] hover:border-[#ff6666]'
	};
	
	const sizes = {
		sm: 'px-3 py-1.5 text-xs',
		md: 'px-6 py-3 text-sm',
		lg: 'px-8 py-4 text-base'
	};
</script>

<button
	class="{baseStyles} {variants[variant]} {sizes[size]} {fullWidth ? 'w-full' : ''} {disabled ? 'opacity-50 cursor-not-allowed' : 'cursor-pointer'}"
	{disabled}
	onclick={onclick}
>
	{@render children?.()}
</button>
