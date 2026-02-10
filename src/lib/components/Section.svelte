<script lang="ts">
	interface Props {
		title?: string;
		subtitle?: string;
		children?: import('svelte').Snippet;
		actions?: import('svelte').Snippet;
	}

	let { title, subtitle, children, actions }: Props = $props();
</script>

<section class="py-12 md:py-16">
	<div class="px-4 mx-auto max-w-7xl sm:px-6 lg:px-8">
		{#if title || subtitle}
			<div class="mb-8 md:mb-12">
				{#if title}
					<div class="flex flex-col md:flex-row md:items-end md:justify-between gap-4">
						<div>
							<h2 class="text-2xl md:text-3xl font-[var(--font-pixel)] text-white uppercase tracking-wider">
								{title}
							</h2>
							{#if subtitle}
								<p class="mt-2 text-[var(--ofl-text-secondary)]">{subtitle}</p>
							{/if}
						</div>
						{#if actions}
							<div class="flex items-center gap-3">
								{@render actions()}
							</div>
						{/if}
					</div>
				{/if}
			</div>
		{/if}
		{@render children?.()}
	</div>
</section>
