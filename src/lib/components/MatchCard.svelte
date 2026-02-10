<script lang="ts">
	import Card from './Card.svelte';
	import Badge from './Badge.svelte';

	interface Props {
		fighter1: { name: string; avatar?: string };
		fighter2: { name: string; avatar?: string };
		status: 'upcoming' | 'live' | 'completed';
		round?: string;
		winner?: 1 | 2;
		onclick?: () => void;
	}

	let { fighter1, fighter2, status, round, winner, onclick }: Props = $props();
</script>

<button class="w-full text-left group" onclick={onclick}>
	<Card variant="bordered" padding="md">
		<div class="flex items-center justify-between gap-2 mb-4">
			{#if status === 'live'}
				<Badge variant="error" size="sm">● LIVE</Badge>
			{:else if status === 'upcoming'}
				<Badge variant="info" size="sm">UPCOMING</Badge>
			{:else}
				<Badge variant="default" size="sm">FINISHED</Badge>
			{/if}
			
			{#if round}
				<span class="text-xs text-[var(--ofl-text-muted)] uppercase tracking-wider">{round}</span>
			{/if}
		</div>
		
		<div class="flex items-center justify-between gap-4">
			<!-- Fighter 1 -->
			<div class="flex items-center gap-3 flex-1">
				{#if fighter1.avatar}
					<img src={fighter1.avatar} alt={fighter1.name} class="w-10 h-10 rounded object-cover border border-[var(--ofl-border)]" />
				{:else}
					<div class="w-10 h-10 rounded bg-[var(--ofl-surface-elevated)] border border-[var(--ofl-border)] flex items-center justify-center">
						<span class="text-xs font-[var(--font-pixel)] text-[var(--ofl-text-muted)]">?</span>
					</div>
				{/if}
				<span class="font-medium text-white truncate {winner === 1 ? 'text-[var(--ofl-success)]' : winner === 2 ? 'text-[var(--ofl-text-muted)]' : ''}">
					{fighter1.name}
				</span>
			</div>
			
			<!-- VS -->
			<div class="flex flex-col items-center px-4">
				<span class="font-[var(--font-pixel)] text-sm text-[var(--ofl-accent)]">VS</span>
			</div>
			
			<!-- Fighter 2 -->
			<div class="flex items-center gap-3 flex-1 justify-end">
				<span class="font-medium text-white truncate text-right {winner === 2 ? 'text-[var(--ofl-success)]' : winner === 1 ? 'text-[var(--ofl-text-muted)]' : ''}">
					{fighter2.name}
				</span>
				{#if fighter2.avatar}
					<img src={fighter2.avatar} alt={fighter2.name} class="w-10 h-10 rounded object-cover border border-[var(--ofl-border)]" />
				{:else}
					<div class="w-10 h-10 rounded bg-[var(--ofl-surface-elevated)] border border-[var(--ofl-border)] flex items-center justify-center">
						<span class="text-xs font-[var(--font-pixel)] text-[var(--ofl-text-muted)]">?</span>
					</div>
				{/if}
			</div>
		</div>
	</Card>
</button>
