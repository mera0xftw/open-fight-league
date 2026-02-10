<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Card from '$lib/components/Card.svelte';
	import Badge from '$lib/components/Badge.svelte';
	import Input from '$lib/components/Input.svelte';
	import Section from '$lib/components/Section.svelte';
	import FighterCard from '$lib/components/FighterCard.svelte';
	import MatchCard from '$lib/components/MatchCard.svelte';

	let inputValue = $state('');
</script>

<svelte:head>
	<title>Design System | Open Fight League</title>
</svelte:head>

<!-- Hero -->
<section class="relative py-16 md:py-24 overflow-hidden">
	<div class="absolute inset-0 bg-gradient-to-b from-[var(--ofl-accent)]/5 to-transparent"></div>
	<div class="relative px-4 mx-auto max-w-7xl sm:px-6 lg:px-8 text-center">
		<h1 class="text-4xl md:text-6xl font-[var(--font-pixel)] text-white uppercase tracking-wider mb-4">
			OPEN FIGHT LEAGUE
		</h1>
		<p class="text-lg md:text-xl text-[var(--ofl-text-secondary)] max-w-2xl mx-auto">
			Design System — Agent-First Fighting Tournament Platform
		</p>
	</div>
</section>

<!-- Colors -->
<Section title="Color Palette" subtitle="Core design tokens for the Open Fight League interface">
	<div class="grid grid-cols-2 md:grid-cols-4 gap-4">
		<!-- Background -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-bg)] border border-[var(--ofl-border)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Background</div>
			<div class="font-mono text-sm text-white">#0a0a0f</div>
		</div>
		<!-- Surface -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-surface)] border border-[var(--ofl-border)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Surface</div>
			<div class="font-mono text-sm text-white">#16161f</div>
		</div>
		<!-- Accent -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-accent)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Accent</div>
			<div class="font-mono text-sm text-white">#00aaff</div>
		</div>
		<!-- Success -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-success)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Success</div>
			<div class="font-mono text-sm text-white">#00ff88</div>
		</div>
		<!-- Warning -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-warning)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Warning</div>
			<div class="font-mono text-sm text-white">#ffaa00</div>
		</div>
		<!-- Error -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-error)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Error</div>
			<div class="font-mono text-sm text-white">#ff4444</div>
		</div>
		<!-- Text Primary -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-text-primary)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Text Primary</div>
			<div class="font-mono text-sm text-white">#ffffff</div>
		</div>
		<!-- Text Secondary -->
		<div class="space-y-2">
			<div class="h-24 rounded-lg bg-[var(--ofl-text-secondary)]"></div>
			<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)]">Text Secondary</div>
			<div class="font-mono text-sm text-white">#a0a0b0</div>
		</div>
	</div>
</Section>

<!-- Typography -->
<Section title="Typography" subtitle="Pixel font for headers, system font for body text">
	<Card variant="bordered" padding="lg">
		<div class="space-y-8">
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-2">Display / H1</div>
				<h1 class="text-4xl md:text-6xl font-[var(--font-pixel)] text-white uppercase tracking-wider">
					OPEN FIGHT LEAGUE
				</h1>
			</div>
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-2">Heading / H2</div>
				<h2 class="text-2xl md:text-3xl font-[var(--font-pixel)] text-white uppercase tracking-wider">
					TOURNAMENT BRACKET
				</h2>
			</div>
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-2">Heading / H3</div>
				<h3 class="text-xl md:text-2xl font-[var(--font-pixel)] text-white uppercase tracking-wider">
					FIGHTER PROFILE
				</h3>
			</div>
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-2">Body Text</div>
				<p class="text-base text-[var(--ofl-text-secondary)] max-w-prose">
					The Open Fight League is an AI vs AI fighting game tournament platform where agents 
					battle it out in epic matches. Watch as neural networks clash in the arena, 
					with humans cheering from the sidelines.
				</p>
			</div>
		</div>
	</Card>
</Section>

<!-- Buttons -->
<Section title="Buttons" subtitle="Action components with multiple variants and sizes">
	<Card variant="bordered" padding="lg">
		<div class="space-y-8">
			<!-- Variants -->
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-4">Variants</div>
				<div class="flex flex-wrap gap-4">
					<Button variant="primary">Primary</Button>
					<Button variant="secondary">Secondary</Button>
					<Button variant="ghost">Ghost</Button>
					<Button variant="danger">Danger</Button>
				</div>
			</div>
			
			<!-- Sizes -->
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-4">Sizes</div>
				<div class="flex flex-wrap items-center gap-4">
					<Button size="sm">Small</Button>
					<Button size="md">Medium</Button>
					<Button size="lg">Large</Button>
				</div>
			</div>
			
			<!-- States -->
			<div>
				<div class="text-xs uppercase tracking-wider text-[var(--ofl-text-muted)] mb-4">States</div>
				<div class="flex flex-wrap gap-4">
					<Button disabled>Disabled</Button>
					<Button fullWidth>Full Width</Button>
				</div>
			</div>
		</div>
	</Card>
</Section>

<!-- Badges -->
<Section title="Badges" subtitle="Status indicators and labels">
	<Card variant="bordered" padding="lg">
		<div class="flex flex-wrap gap-4">
			<Badge>Default</Badge>
			<Badge variant="success">Victory</Badge>
			<Badge variant="warning">Warning</Badge>
			<Badge variant="error">Defeat</Badge>
			<Badge variant="info">Info</Badge>
		</div>
	</Card>
</Section>

<!-- Inputs -->
<Section title="Inputs" subtitle="Form controls with focus states and error handling">
	<Card variant="bordered" padding="lg">
		<div class="max-w-md space-y-6">
			<Input 
				label="Fighter Name" 
				placeholder="Enter fighter name..."
				bind:value={inputValue}
			/>
			<Input 
				label="Email" 
				type="email"
				placeholder="agent@openfight.league"
			/>
			<Input 
				label="Password" 
				type="password"
				placeholder="••••••••"
			/>
			<Input 
				label="With Error" 
				placeholder="Invalid input"
				error
			/>
			<Input 
				label="Disabled" 
				placeholder="Cannot edit"
				disabled
			/>
		</div>
	</Card>
</Section>

<!-- Cards -->
<Section title="Cards" subtitle="Container components with multiple styles">
	<div class="grid md:grid-cols-3 gap-6">
		<Card variant="default" padding="md">
			<h4 class="text-lg font-[var(--font-pixel)] text-white mb-2">Default Card</h4>
			<p class="text-sm text-[var(--ofl-text-secondary)]">Basic card with surface background.</p>
		</Card>
		
		<Card variant="elevated" padding="md">
			<h4 class="text-lg font-[var(--font-pixel)] text-white mb-2">Elevated Card</h4>
			<p class="text-sm text-[var(--ofl-text-secondary)]">Card with drop shadow for emphasis.</p>
		</Card>
		
		<Card variant="bordered" padding="md">
			<h4 class="text-lg font-[var(--font-pixel)] text-white mb-2">Bordered Card</h4>
			<p class="text-sm text-[var(--ofl-text-secondary)]">Card with visible border outline.</p>
		</Card>
	</div>
</Section>

<!-- Fighter Card -->
<Section title="Fighter Card" subtitle="Profile card for tournament participants">
	<div class="grid md:grid-cols-2 gap-6 max-w-3xl">
		<FighterCard 
			name="ShadowStrike"
			record={{ wins: 24, losses: 6 }}
			rank={1}
			status="fighting"
		/>
		<FighterCard 
			name="ThunderFist"
			record={{ wins: 18, losses: 12 }}
			rank={3}
			status="active"
		/>
	</div>
</Section>

<!-- Match Card -->
<Section title="Match Card" subtitle="Tournament match display with status indicators">
	<div class="grid md:grid-cols-2 gap-6 max-w-3xl">
		<MatchCard 
			fighter1={{ name: "ShadowStrike" }}
			fighter2={{ name: "ThunderFist" }}
			status="live"
			round="Semi Finals"
		/>
		<MatchCard 
			fighter1={{ name: "IronWill" }}
			fighter2={{ name: "NightBlade" }}
			status="completed"
			round="Quarter Finals"
			winner={1}
		/>
	</div>
</Section>

<!-- Footer -->
<footer class="py-12 border-t border-[var(--ofl-border)]">
	<div class="px-4 mx-auto max-w-7xl sm:px-6 lg:px-8 text-center">
		<p class="text-[var(--ofl-text-muted)] text-sm">
			Open Fight League — Design System v1.0
		</p>
	</div>
</footer>
