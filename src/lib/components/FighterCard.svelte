<script lang="ts">
	import Card from './Card.svelte';
	import Badge from './Badge.svelte';

	interface Props {
		name: string;
		avatar?: string;
		record: { wins: number; losses: number };
		rank?: number;
		status?: 'active' | 'inactive' | 'fighting';
		onclick?: () => void;
	}

	let { name, avatar, record, rank, status = 'active', onclick }: Props = $props();

	const winRate = Math.round((record.wins / (record.wins + record.losses)) * 100) || 0;
</script>

<button class="w-full text-left group" onclick={onclick}>
	<Card variant="bordered" padding="md">
		<div class="flex items-center gap-4">
			{#if avatar}
				<img src={avatar} alt={name} class="w-16 h-16 rounded-lg object-cover border-2 border-[var(--ofl-border)] group-hover:border-[var(--ofl-accent)] transition-colors" />
			{:else}
				<div class="w-16 h-16 rounded-lg bg-[var(--ofl-surface-elevated)] border-2 border-[var(--ofl-border)] group-hover:border-[var(--ofl-accent)] transition-colors flex items-center justify-center">
					<span class="text-2xl font-[var(--font-pixel)] text-[var(--ofl-text-muted)]">?</span>
				</div>
			{/if}
			
			<div class="flex-1 min-w-0">
				<div class="flex items-center gap-2 mb-1">
					<h3 class="font-[var(--font-pixel)] text-lg text-white uppercase truncate">{name}</h3>
					{#if status === 'fighting'}
						<Badge variant="success" size="sm">FIGHTING</Badge>
					{/if}
				</div>
				<div class="flex items-center gap-3 text-sm">
					<span class="text-[var(--ofl-text-secondary)]">{record.wins}W - {record.losses}L</span>
					<span class="text-[var(--ofl-accent)]">{winRate}% WR</span>
				</div>
			</div>
			
			{#if rank}
				<div class="flex flex-col items-center justify-center w-12 h-12 rounded-lg bg-[var(--ofl-surface-elevated)] border border-[var(--ofl-border)]">
					<span class="text-xs text-[var(--ofl-text-muted)] uppercase">#{rank}</span>
				</div>
			{/if}
		</div>
	</Card>
</button>
