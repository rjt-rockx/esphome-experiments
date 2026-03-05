<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Badge } from '$lib/components/ui/badge';
	import { Input } from '$lib/components/ui/input';
	import { Textarea } from '$lib/components/ui/textarea';
	import { Checkbox } from '$lib/components/ui/checkbox';
	import { Switch } from '$lib/components/ui/switch';
	import { Slider } from '$lib/components/ui/slider';
	import { Progress } from '$lib/components/ui/progress';
	import { Separator } from '$lib/components/ui/separator';
	import { Skeleton } from '$lib/components/ui/skeleton';
	import { Spinner } from '$lib/components/ui/spinner';
	import { Label } from '$lib/components/ui/label';
	import { RadioGroup, RadioGroupItem } from '$lib/components/ui/radio-group';
	import { Toggle } from '$lib/components/ui/toggle';
	import { ToggleGroup, ToggleGroupItem } from '$lib/components/ui/toggle-group';
	import * as Card from '$lib/components/ui/card';
	import * as Alert from '$lib/components/ui/alert';
	import * as Accordion from '$lib/components/ui/accordion';
	import * as Tabs from '$lib/components/ui/tabs';
	import * as Dialog from '$lib/components/ui/dialog';
	import * as AlertDialog from '$lib/components/ui/alert-dialog';
	import * as Sheet from '$lib/components/ui/sheet';
	import * as Select from '$lib/components/ui/select';
	import * as Table from '$lib/components/ui/table';
	import * as Avatar from '$lib/components/ui/avatar';
	import * as Tooltip from '$lib/components/ui/tooltip';
	import * as Popover from '$lib/components/ui/popover';
	import * as HoverCard from '$lib/components/ui/hover-card';
	import * as Breadcrumb from '$lib/components/ui/breadcrumb';
	import * as DropdownMenu from '$lib/components/ui/dropdown-menu';
	import * as Collapsible from '$lib/components/ui/collapsible';
	import { Toaster } from '$lib/components/ui/sonner';
	import { toast } from 'svelte-sonner';
	import { toggleMode, mode } from 'mode-watcher';

	import Icon from '@iconify/svelte';

	// Font picker options
	const bodyFonts = [
		{ value: 'Inter', label: 'Inter' },
		{ value: 'Instrument Sans', label: 'Instrument Sans' },
		{ value: 'DM Sans', label: 'DM Sans' },
		{ value: 'Figtree', label: 'Figtree' },
		{ value: 'Geist', label: 'Geist' },
		{ value: 'Plus Jakarta Sans', label: 'Plus Jakarta Sans' },
		{ value: 'Albert Sans', label: 'Albert Sans' },
		{ value: 'Manrope', label: 'Manrope' },
		{ value: 'Onest', label: 'Onest' },
		{ value: 'Outfit', label: 'Outfit' }
	];

	const headingFonts = [
		{ value: 'inherit', label: 'Same as body' },
		...bodyFonts
	];

	const monoFonts = [
		{ value: 'IBM Plex Mono', label: 'IBM Plex Mono' },
		{ value: 'JetBrains Mono', label: 'JetBrains Mono' },
		{ value: 'Fira Code', label: 'Fira Code' },
		{ value: 'Source Code Pro', label: 'Source Code Pro' },
		{ value: 'Geist Mono', label: 'Geist Mono' },
		{ value: 'DM Mono', label: 'DM Mono' },
		{ value: 'Space Mono', label: 'Space Mono' },
		{ value: 'Roboto Mono', label: 'Roboto Mono' }
	];

	let bodyFont = $state('Figtree');
	let headingFont = $state('inherit');
	let monoFont = $state('IBM Plex Mono');

	// Style options
	let radius = $state(0.75);
	let spacing = $state(0.25);
	let cardStyle = $state<'default' | 'bordered' | 'elevated' | 'flat'>('default');

	const radiusOptions = [0, 0.25, 0.5, 0.75, 1.0, 1.5];
	const spacingOptions = [
		{ value: 0.2, label: 'Compact' },
		{ value: 0.25, label: 'Default' },
		{ value: 0.3, label: 'Comfortable' }
	];

	function resetStyles() {
		bodyFont = 'Figtree';
		headingFont = 'inherit';
		monoFont = 'IBM Plex Mono';
		radius = 0.75;
		spacing = 0.25;
		cardStyle = 'default';
	}

	// Build Google Fonts URL with all options loaded upfront
	const allFontFamilies = [
		'Inter:wght@300;400;500;600;700',
		'Instrument+Sans:wght@400;500;600;700',
		'DM+Sans:wght@300;400;500;600;700',
		'Figtree:wght@300;400;500;600;700',
		'Geist:wght@300;400;500;600;700',
		'Plus+Jakarta+Sans:wght@400;500;600;700',
		'Albert+Sans:wght@300;400;500;600;700',
		'Manrope:wght@300;400;500;600;700',
		'Onest:wght@300;400;500;600;700',
		'Outfit:wght@300;400;500;600;700',
		'IBM+Plex+Mono:wght@400;500;600;700',
		'JetBrains+Mono:wght@400;500;600;700',
		'Fira+Code:wght@400;500;600;700',
		'Source+Code+Pro:wght@400;500;600;700',
		'Geist+Mono:wght@400;500;600;700',
		'DM+Mono:wght@400;500',
		'Space+Mono:wght@400;700',
		'Roboto+Mono:wght@400;500;600;700'
	];
	const googleFontsUrl = `https://fonts.googleapis.com/css2?${allFontFamilies.map((f) => `family=${f}`).join('&')}&display=swap`;

	const resolvedHeading = $derived(headingFont === 'inherit' ? bodyFont : headingFont);
	const customStyle = $derived(
		`--font-body: '${bodyFont}', system-ui, sans-serif; --font-heading: '${resolvedHeading}', system-ui, sans-serif; --font-mono: '${monoFont}', ui-monospace, monospace; --radius: ${radius}rem; --spacing: ${spacing}rem;`
	);

	let switchChecked = $state(true);
	let checkboxChecked = $state(true);

	let sliderValue = $state([33]);
	let progressValue = $state(60);
	let radioValue = $state('comfortable');
	let selectValue = $state<string>('apple');
	let collapsibleOpen = $state(false);

	// Icon libraries — same semantic icons across sets for comparison
	const iconLibraries = [
		{ value: 'lucide', label: 'Lucide' },
		{ value: 'mdi', label: 'Material Design Icons' },
		{ value: 'ph', label: 'Phosphor' },
		{ value: 'tabler', label: 'Tabler' },
		{ value: 'heroicons', label: 'Heroicons' },
		{ value: 'solar', label: 'Solar' },
		{ value: 'ri', label: 'Remix Icon' },
		{ value: 'carbon', label: 'Carbon' },
		{ value: 'ic', label: 'Google Material' }
	];

	// Map of semantic icon names to each library's prefix:name
	// Helper to create icon entries — keeps the map DRY
	function lib(prefix: string, icons: Record<string, string>): Record<string, string> {
		return Object.fromEntries(Object.entries(icons).map(([k, v]) => [k, `${prefix}:${v}`]));
	}

	const iconMap: Record<string, Record<string, string>> = {
		lucide: lib('lucide', {
			home: 'house', settings: 'settings', user: 'user', search: 'search',
			bell: 'bell', mail: 'mail', heart: 'heart', star: 'star',
			plus: 'plus', trash: 'trash-2', edit: 'pencil', check: 'check',
			x: 'x', chevronDown: 'chevron-down', sun: 'sun', moon: 'moon',
			wifi: 'wifi', bluetooth: 'bluetooth', cpu: 'cpu', thermometer: 'thermometer',
			zap: 'zap', eye: 'eye', lock: 'lock', globe: 'globe',
			bold: 'bold', italic: 'italic', underline: 'underline',
			terminal: 'terminal', circleAlert: 'circle-alert',
			alignLeft: 'align-left', alignCenter: 'align-center', alignRight: 'align-right',
			chevronsUpDown: 'chevrons-up-down', copy: 'copy',
			arrowLeft: 'arrow-left', type: 'type', palette: 'palette', rotateCcw: 'rotate-ccw'
		}),
		mdi: lib('mdi', {
			home: 'home', settings: 'cog', user: 'account', search: 'magnify',
			bell: 'bell', mail: 'email', heart: 'heart', star: 'star',
			plus: 'plus', trash: 'delete', edit: 'pencil', check: 'check',
			x: 'close', chevronDown: 'chevron-down', sun: 'white-balance-sunny', moon: 'moon-waning-crescent',
			wifi: 'wifi', bluetooth: 'bluetooth', cpu: 'chip', thermometer: 'thermometer',
			zap: 'flash', eye: 'eye', lock: 'lock', globe: 'earth',
			bold: 'format-bold', italic: 'format-italic', underline: 'format-underline',
			terminal: 'console', circleAlert: 'alert-circle',
			alignLeft: 'format-align-left', alignCenter: 'format-align-center', alignRight: 'format-align-right',
			chevronsUpDown: 'unfold-more-horizontal', copy: 'content-copy',
			arrowLeft: 'arrow-left', type: 'format-text', palette: 'palette', rotateCcw: 'restore'
		}),
		ph: lib('ph', {
			home: 'house', settings: 'gear', user: 'user', search: 'magnifying-glass',
			bell: 'bell', mail: 'envelope-simple', heart: 'heart', star: 'star',
			plus: 'plus', trash: 'trash', edit: 'pencil-simple', check: 'check',
			x: 'x', chevronDown: 'caret-down', sun: 'sun', moon: 'moon',
			wifi: 'wifi-high', bluetooth: 'bluetooth', cpu: 'cpu', thermometer: 'thermometer',
			zap: 'lightning', eye: 'eye', lock: 'lock', globe: 'globe',
			bold: 'text-bolder', italic: 'text-italic', underline: 'text-underline',
			terminal: 'terminal', circleAlert: 'warning-circle',
			alignLeft: 'text-align-left', alignCenter: 'text-align-center', alignRight: 'text-align-right',
			chevronsUpDown: 'caret-up-down', copy: 'copy',
			arrowLeft: 'arrow-left', type: 'text-aa', palette: 'palette', rotateCcw: 'arrow-counter-clockwise'
		}),
		tabler: lib('tabler', {
			home: 'home', settings: 'settings', user: 'user', search: 'search',
			bell: 'bell', mail: 'mail', heart: 'heart', star: 'star',
			plus: 'plus', trash: 'trash', edit: 'pencil', check: 'check',
			x: 'x', chevronDown: 'chevron-down', sun: 'sun', moon: 'moon',
			wifi: 'wifi', bluetooth: 'bluetooth', cpu: 'cpu', thermometer: 'temperature',
			zap: 'bolt', eye: 'eye', lock: 'lock', globe: 'world',
			bold: 'bold', italic: 'italic', underline: 'underline',
			terminal: 'terminal-2', circleAlert: 'alert-circle',
			alignLeft: 'align-left', alignCenter: 'align-center', alignRight: 'align-right',
			chevronsUpDown: 'selector', copy: 'copy',
			arrowLeft: 'arrow-left', type: 'typography', palette: 'palette', rotateCcw: 'rotate'
		}),
		heroicons: lib('heroicons', {
			home: 'home', settings: 'cog-6-tooth', user: 'user', search: 'magnifying-glass',
			bell: 'bell', mail: 'envelope', heart: 'heart', star: 'star',
			plus: 'plus', trash: 'trash', edit: 'pencil', check: 'check',
			x: 'x-mark', chevronDown: 'chevron-down', sun: 'sun', moon: 'moon',
			wifi: 'wifi', bluetooth: 'signal', cpu: 'cpu-chip', thermometer: 'beaker',
			zap: 'bolt', eye: 'eye', lock: 'lock-closed', globe: 'globe-alt',
			bold: 'bold', italic: 'italic', underline: 'underline',
			terminal: 'command-line', circleAlert: 'exclamation-circle',
			alignLeft: 'bars-3-bottom-left', alignCenter: 'bars-3', alignRight: 'bars-3-bottom-right',
			chevronsUpDown: 'chevron-up-down', copy: 'document-duplicate',
			arrowLeft: 'arrow-left', type: 'language', palette: 'swatch', rotateCcw: 'arrow-path'
		}),
		solar: lib('solar', {
			home: 'home-2-linear', settings: 'settings-linear', user: 'user-linear', search: 'magnifer-linear',
			bell: 'bell-linear', mail: 'letter-linear', heart: 'heart-linear', star: 'star-linear',
			plus: 'add-circle-linear', trash: 'trash-bin-trash-linear', edit: 'pen-linear', check: 'check-circle-linear',
			x: 'close-circle-linear', chevronDown: 'alt-arrow-down-linear', sun: 'sun-linear', moon: 'moon-linear',
			wifi: 'wi-fi-router-linear', bluetooth: 'bluetooth-linear', cpu: 'cpu-bolt-linear', thermometer: 'temperature-linear',
			zap: 'bolt-linear', eye: 'eye-linear', lock: 'lock-linear', globe: 'global-linear',
			bold: 'text-bold-linear', italic: 'text-italic-linear', underline: 'text-underline-linear',
			terminal: 'command-linear', circleAlert: 'danger-circle-linear',
			alignLeft: 'align-left-linear', alignCenter: 'align-horizontal-center-linear', alignRight: 'align-right-linear',
			chevronsUpDown: 'sort-vertical-linear', copy: 'copy-linear',
			arrowLeft: 'arrow-left-linear', type: 'text-linear', palette: 'pallete-2-linear', rotateCcw: 'restart-linear'
		}),
		ri: lib('ri', {
			home: 'home-line', settings: 'settings-3-line', user: 'user-line', search: 'search-line',
			bell: 'notification-3-line', mail: 'mail-line', heart: 'heart-line', star: 'star-line',
			plus: 'add-line', trash: 'delete-bin-line', edit: 'pencil-line', check: 'check-line',
			x: 'close-line', chevronDown: 'arrow-down-s-line', sun: 'sun-line', moon: 'moon-line',
			wifi: 'wifi-line', bluetooth: 'bluetooth-line', cpu: 'cpu-line', thermometer: 'temp-hot-line',
			zap: 'flashlight-line', eye: 'eye-line', lock: 'lock-line', globe: 'global-line',
			bold: 'bold', italic: 'italic', underline: 'underline',
			terminal: 'terminal-line', circleAlert: 'error-warning-line',
			alignLeft: 'align-left', alignCenter: 'align-center', alignRight: 'align-right',
			chevronsUpDown: 'expand-up-down-line', copy: 'file-copy-line',
			arrowLeft: 'arrow-left-line', type: 'font-size', palette: 'palette-line', rotateCcw: 'restart-line'
		}),
		carbon: lib('carbon', {
			home: 'home', settings: 'settings', user: 'user', search: 'search',
			bell: 'notification', mail: 'email', heart: 'favorite', star: 'star',
			plus: 'add', trash: 'trash-can', edit: 'edit', check: 'checkmark',
			x: 'close', chevronDown: 'chevron-down', sun: 'sun', moon: 'moon',
			wifi: 'wifi', bluetooth: 'bluetooth', cpu: 'chip', thermometer: 'temperature',
			zap: 'flash', eye: 'view', lock: 'locked', globe: 'earth',
			bold: 'text-bold', italic: 'text-italic', underline: 'text-underline',
			terminal: 'terminal', circleAlert: 'warning-alt',
			alignLeft: 'text-align-left', alignCenter: 'text-align-center', alignRight: 'text-align-right',
			chevronsUpDown: 'chevron-sort', copy: 'copy',
			arrowLeft: 'arrow-left', type: 'text-font', palette: 'color-palette', rotateCcw: 'reset'
		}),
		ic: lib('ic', {
			home: 'outline-home', settings: 'outline-settings', user: 'outline-person', search: 'outline-search',
			bell: 'outline-notifications', mail: 'outline-mail', heart: 'outline-favorite', star: 'outline-star',
			plus: 'outline-add', trash: 'outline-delete', edit: 'outline-edit', check: 'outline-check',
			x: 'outline-close', chevronDown: 'outline-keyboard-arrow-down', sun: 'outline-wb-sunny', moon: 'outline-dark-mode',
			wifi: 'outline-wifi', bluetooth: 'outline-bluetooth', cpu: 'outline-memory', thermometer: 'outline-thermostat',
			zap: 'outline-flash-on', eye: 'outline-visibility', lock: 'outline-lock', globe: 'outline-language',
			bold: 'outline-format-bold', italic: 'outline-format-italic', underline: 'outline-format-underline',
			terminal: 'outline-terminal', circleAlert: 'outline-error',
			alignLeft: 'outline-format-align-left', alignCenter: 'outline-format-align-center', alignRight: 'outline-format-align-right',
			chevronsUpDown: 'outline-unfold-more', copy: 'outline-content-copy',
			arrowLeft: 'outline-arrow-back', type: 'outline-text-fields', palette: 'outline-palette', rotateCcw: 'outline-restore'
		})
	};

	let iconLib = $state('lucide');
	const iconNames = Object.keys(iconMap.lucide);
	const icons = $derived(iconMap[iconLib]);

	// Platform patterns state
	let segmentedValue = $state('overview');
	let stepperValue = $state(3);
	const chipFilters = new Set<string>();
	let activeChips = $state<string[]>([]);
	function toggleChip(chip: string) {
		if (activeChips.includes(chip)) {
			activeChips = activeChips.filter((c) => c !== chip);
		} else {
			activeChips = [...activeChips, chip];
		}
	}
	let iosWifi = $state(true);
	let iosBluetooth = $state(true);
	let iosAirDrop = $state('everyone');

	const fruits: Record<string, string> = {
		apple: 'Apple',
		banana: 'Banana',
		cherry: 'Cherry',
		dragonfruit: 'Dragon Fruit'
	};
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link rel="stylesheet" href={googleFontsUrl} />
</svelte:head>

<Toaster />

<div class="min-h-screen bg-background" style={customStyle} data-card-style={cardStyle}>
	<!-- Style Customizer Bar -->
	<div class="sticky top-0 z-40 border-b border-border bg-background/95 backdrop-blur">
		<div class="mx-auto max-w-5xl px-6 py-3">
			<div class="flex flex-wrap items-center gap-x-6 gap-y-3">
				<!-- Fonts -->
				<div class="flex items-center gap-3">
					<div class="flex items-center gap-1.5 text-sm font-medium text-muted-foreground">
						<Icon icon={icons.type} class="size-3.5" />
						Fonts
					</div>
					<div class="flex items-center gap-1.5">
						<span class="text-xs text-muted-foreground">Body</span>
						<Select.Root type="single" bind:value={bodyFont}>
							<Select.Trigger size="sm" class="h-7 min-w-[130px] text-xs">
								{bodyFont}
							</Select.Trigger>
							<Select.Content>
								{#each bodyFonts as font (font.value)}
									<Select.Item value={font.value} label={font.label} />
								{/each}
							</Select.Content>
						</Select.Root>
					</div>
					<div class="flex items-center gap-1.5">
						<span class="text-xs text-muted-foreground">Heading</span>
						<Select.Root type="single" bind:value={headingFont}>
							<Select.Trigger size="sm" class="h-7 min-w-[130px] text-xs">
								{headingFont === 'inherit' ? 'Same as body' : headingFont}
							</Select.Trigger>
							<Select.Content>
								{#each headingFonts as font (font.value)}
									<Select.Item value={font.value} label={font.label} />
								{/each}
							</Select.Content>
						</Select.Root>
					</div>
					<div class="flex items-center gap-1.5">
						<span class="text-xs text-muted-foreground">Mono</span>
						<Select.Root type="single" bind:value={monoFont}>
							<Select.Trigger size="sm" class="h-7 min-w-[130px] text-xs">
								{monoFont}
							</Select.Trigger>
							<Select.Content>
								{#each monoFonts as font (font.value)}
									<Select.Item value={font.value} label={font.label} />
								{/each}
							</Select.Content>
						</Select.Root>
					</div>
				</div>

				<Separator orientation="vertical" class="hidden h-6 sm:block" />

				<!-- Radius -->
				<div class="flex items-center gap-3">
					<div class="flex items-center gap-1.5 text-sm font-medium text-muted-foreground">
						<Icon icon={icons.palette} class="size-3.5" />
						Style
					</div>
					<div class="flex items-center gap-1.5">
						<span class="text-xs text-muted-foreground">Radius</span>
						<div class="flex items-center gap-1">
							{#each radiusOptions as r (r)}
								<button
									onclick={() => (radius = r)}
									class="flex size-7 items-center justify-center rounded-md border text-xs transition-colors {radius === r ? 'border-primary bg-primary text-primary-foreground' : 'border-border bg-card hover:bg-accent'}"
								>
									{r}
								</button>
							{/each}
						</div>
					</div>
				</div>

				<!-- Spacing -->
				<div class="flex items-center gap-1.5">
					<span class="text-xs text-muted-foreground">Spacing</span>
					<div class="flex items-center gap-1">
						{#each spacingOptions as opt (opt.value)}
							<button
								onclick={() => (spacing = opt.value)}
								class="h-7 rounded-md border px-2 text-xs transition-colors {spacing === opt.value ? 'border-primary bg-primary text-primary-foreground' : 'border-border bg-card hover:bg-accent'}"
							>
								{opt.label}
							</button>
						{/each}
					</div>
				</div>

				<!-- Card style -->
				<div class="flex items-center gap-1.5">
					<span class="text-xs text-muted-foreground">Cards</span>
					<Select.Root type="single" bind:value={cardStyle}>
						<Select.Trigger size="sm" class="h-7 min-w-[100px] text-xs">
							{cardStyle === 'default' ? 'Default' : cardStyle === 'bordered' ? 'Bordered' : cardStyle === 'elevated' ? 'Elevated' : 'Flat'}
						</Select.Trigger>
						<Select.Content>
							<Select.Item value="default" label="Default" />
							<Select.Item value="bordered" label="Bordered" />
							<Select.Item value="elevated" label="Elevated" />
							<Select.Item value="flat" label="Flat" />
						</Select.Content>
					</Select.Root>
				</div>

				<Separator orientation="vertical" class="hidden h-6 sm:block" />

				<!-- Reset -->
				<Button variant="ghost" size="sm" class="h-7 gap-1.5 text-xs" onclick={resetStyles}>
					<Icon icon={icons.rotateCcw} class="size-3" />
					Reset
				</Button>
			</div>
		</div>
	</div>

	<!-- Header -->
	<header class="border-b border-border bg-background">
		<div class="mx-auto flex max-w-5xl items-center justify-between px-6 py-4">
			<div class="flex items-center gap-3">
				<a href="/" class="flex items-center gap-2 text-muted-foreground hover:text-foreground">
					<Icon icon={icons.arrowLeft} class="size-4" />
					Back
				</a>
				<Separator orientation="vertical" class="h-6" />
				<span class="text-lg font-semibold">Kitchen sink</span>
			</div>
			<Button variant="ghost" size="icon" onclick={toggleMode} aria-label="Toggle theme">
				{#if mode.current === 'dark'}
					<Icon icon={icons.sun} class="size-4" />
				{:else}
					<Icon icon={icons.moon} class="size-4" />
				{/if}
			</Button>
		</div>
	</header>

	<main class="mx-auto max-w-5xl space-y-12 px-6 py-10">
		<!-- Typography -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Typography</h2>
			<div class="space-y-3">
				<h1 class="text-4xl font-semibold tracking-tight">Heading 1</h1>
				<h2 class="text-3xl font-semibold tracking-tight">Heading 2</h2>
				<h3 class="text-2xl font-semibold tracking-tight">Heading 3</h3>
				<h4 class="text-xl font-semibold tracking-tight">Heading 4</h4>
				<p class="text-base leading-7">
					This is body text. ESPHome is an open-source system to control your microcontrollers by
					simple yet powerful configuration files and control them remotely through home automation
					systems.
				</p>
				<p class="text-sm text-muted-foreground">This is muted secondary text.</p>
				<p class="text-sm"><code class="rounded bg-muted px-1.5 py-0.5 font-mono">inline code</code> within
					a paragraph.</p>
			</div>
		</section>

		<Separator />

		<!-- Icons -->
		<section class="space-y-4">
			<div class="flex items-center justify-between">
				<h2 class="text-2xl font-semibold">Icons</h2>
				<Select.Root type="single" bind:value={iconLib}>
					<Select.Trigger size="sm" class="h-8 w-[200px] text-xs">
						{iconLibraries.find((l) => l.value === iconLib)?.label ?? iconLib}
					</Select.Trigger>
					<Select.Content>
						{#each iconLibraries as lib (lib.value)}
							<Select.Item value={lib.value} label={lib.label} />
						{/each}
					</Select.Content>
				</Select.Root>
			</div>
			<div class="grid grid-cols-6 gap-3 sm:grid-cols-8 md:grid-cols-12">
				{#each iconNames as name (name)}
					<Tooltip.Provider>
						<Tooltip.Root>
							<Tooltip.Trigger>
								{#snippet child({ props })}
									<div
										class="flex flex-col items-center gap-1.5 rounded-lg border border-border p-3 transition-colors hover:bg-muted/50"
										{...props}
									>
										<Icon icon={iconMap[iconLib][name]} class="size-5" />
									</div>
								{/snippet}
							</Tooltip.Trigger>
							<Tooltip.Content>
								<p class="font-mono text-xs">{iconMap[iconLib][name]}</p>
							</Tooltip.Content>
						</Tooltip.Root>
					</Tooltip.Provider>
				{/each}
			</div>
			<p class="text-xs text-muted-foreground">
				Showing {iconNames.length} icons from <span class="font-medium">{iconLibraries.find((l) => l.value === iconLib)?.label}</span> via Iconify. Switch libraries above to compare styles.
			</p>
		</section>

		<Separator />

		<!-- Buttons -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Buttons</h2>
			<div class="space-y-4">
				<div class="flex flex-wrap items-center gap-3">
					<Button>Default</Button>
					<Button variant="secondary">Secondary</Button>
					<Button variant="destructive">Destructive</Button>
					<Button variant="outline">Outline</Button>
					<Button variant="ghost">Ghost</Button>
					<Button variant="link">Link</Button>
				</div>
				<div class="flex flex-wrap items-center gap-3">
					<Button size="lg">Large</Button>
					<Button size="default">Default</Button>
					<Button size="sm">Small</Button>
					<Button size="icon"><Icon icon={icons.plus} class="size-4" /></Button>
				</div>
				<div class="flex flex-wrap items-center gap-3">
					<Button><Icon icon={icons.mail} class="size-4" />Login with email</Button>
					<Button variant="outline"><Icon icon={icons.plus} class="size-4" />Create device</Button>
					<Button variant="secondary"><Icon icon={icons.settings} class="size-4" />Settings</Button>
					<Button disabled>Disabled</Button>
					<Button variant="outline" disabled>Disabled outline</Button>
				</div>
			</div>
		</section>

		<Separator />

		<!-- Badges -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Badges</h2>
			<div class="flex flex-wrap items-center gap-3">
				<Badge>Default</Badge>
				<Badge variant="secondary">Secondary</Badge>
				<Badge variant="destructive">Destructive</Badge>
				<Badge variant="outline">Outline</Badge>
			</div>
		</section>

		<Separator />

		<!-- Inputs -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Inputs</h2>
			<div class="grid max-w-md gap-4">
				<div class="grid gap-2">
					<Label for="email-input">Email</Label>
					<Input id="email-input" type="email" placeholder="name@example.com" />
				</div>
				<div class="grid gap-2">
					<Label for="disabled-input">Disabled</Label>
					<Input id="disabled-input" disabled placeholder="Disabled input" />
				</div>
				<div class="grid gap-2">
					<Label for="textarea-input">Bio</Label>
					<Textarea id="textarea-input" placeholder="Tell us about yourself" />
				</div>
			</div>
		</section>

		<Separator />

		<!-- Select -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Select</h2>
			<div class="max-w-xs">
				<Select.Root type="single" bind:value={selectValue}>
					<Select.Trigger class="w-full">
						{fruits[selectValue] ?? 'Select a fruit'}
					</Select.Trigger>
					<Select.Content>
						<Select.Item value="apple" label="Apple" />
						<Select.Item value="banana" label="Banana" />
						<Select.Item value="cherry" label="Cherry" />
						<Select.Item value="dragonfruit" label="Dragon Fruit" />
					</Select.Content>
				</Select.Root>
			</div>
		</section>

		<Separator />

		<!-- Form Controls -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Form controls</h2>
			<div class="grid max-w-md gap-6">
				<!-- Checkbox -->
				<div class="flex items-center gap-2">
					<Checkbox id="terms" bind:checked={checkboxChecked} />
					<Label for="terms">Accept terms and conditions</Label>
				</div>

				<!-- Switch -->
				<div class="flex items-center gap-2">
					<Switch id="airplane" bind:checked={switchChecked} />
					<Label for="airplane">Airplane mode</Label>
				</div>

				<!-- Radio Group -->
				<div class="grid gap-2">
					<Label>Notification preference</Label>
					<RadioGroup bind:value={radioValue}>
						<div class="flex items-center gap-2">
							<RadioGroupItem value="all" id="radio-all" />
							<Label for="radio-all" class="font-normal">All new messages</Label>
						</div>
						<div class="flex items-center gap-2">
							<RadioGroupItem value="comfortable" id="radio-comfortable" />
							<Label for="radio-comfortable" class="font-normal">Direct messages and mentions</Label>
						</div>
						<div class="flex items-center gap-2">
							<RadioGroupItem value="none" id="radio-none" />
							<Label for="radio-none" class="font-normal">Nothing</Label>
						</div>
					</RadioGroup>
				</div>

				<!-- Slider -->
				<div class="grid gap-2">
					<Label>Volume — {sliderValue[0]}%</Label>
					<Slider bind:value={sliderValue} max={100} step={1} />
				</div>
			</div>
		</section>

		<Separator />

		<!-- Toggle & Toggle Group -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Toggle</h2>
			<div class="space-y-4">
				<div class="flex flex-wrap gap-3">
					<Toggle aria-label="Toggle bold"><Icon icon={icons.bold} class="size-4" /></Toggle>
					<Toggle aria-label="Toggle italic"><Icon icon={icons.italic} class="size-4" /></Toggle>
					<Toggle variant="outline" aria-label="Toggle underline"
						><Icon icon={icons.underline} class="size-4" /></Toggle
					>
				</div>
				<div>
					<p class="mb-2 text-sm text-muted-foreground">Toggle group (single)</p>
					<ToggleGroup type="single" variant="outline" value="center">
						<ToggleGroupItem value="left" aria-label="Align left"
							><Icon icon={icons.alignLeft} class="size-4" /></ToggleGroupItem
						>
						<ToggleGroupItem value="center" aria-label="Align center"
							><Icon icon={icons.alignCenter} class="size-4" /></ToggleGroupItem
						>
						<ToggleGroupItem value="right" aria-label="Align right"
							><Icon icon={icons.alignRight} class="size-4" /></ToggleGroupItem
						>
					</ToggleGroup>
				</div>
			</div>
		</section>

		<Separator />

		<!-- Cards -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Cards</h2>
			<div class="grid gap-4 sm:grid-cols-2">
				<Card.Root>
					<Card.Header>
						<Card.Title>ESP32-S3 DevKit</Card.Title>
						<Card.Description>A powerful development board with Wi-Fi and Bluetooth.</Card.Description>
					</Card.Header>
					<Card.Content>
						<p class="text-sm text-muted-foreground">
							This board supports all major ESPHome features including Bluetooth proxy, voice
							assistant, and more.
						</p>
					</Card.Content>
					<Card.Footer class="flex justify-between">
						<Button variant="outline">Learn more</Button>
						<Button>Add device</Button>
					</Card.Footer>
				</Card.Root>

				<Card.Root>
					<Card.Header>
						<Card.Title>Notifications</Card.Title>
						<Card.Description>You have 3 unread messages.</Card.Description>
					</Card.Header>
					<Card.Content class="grid gap-3">
						{#each [{ title: 'Update available', desc: 'ESPHome 2024.9.2 is ready.' }, { title: 'Device online', desc: 'Living room sensor reconnected.' }, { title: 'Build complete', desc: 'Firmware compiled successfully.' }] as notification (notification.title)}
							<div class="flex items-start gap-3">
								<span class="mt-0.5 flex size-2 rounded-full bg-primary"></span>
								<div>
									<p class="text-sm font-medium leading-none">{notification.title}</p>
									<p class="mt-1 text-sm text-muted-foreground">{notification.desc}</p>
								</div>
							</div>
						{/each}
					</Card.Content>
					<Card.Footer>
						<Button class="w-full" variant="outline">Mark all as read</Button>
					</Card.Footer>
				</Card.Root>
			</div>
		</section>

		<Separator />

		<!-- Alerts -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Alerts</h2>
			<div class="grid gap-4">
				<Alert.Root>
					<Icon icon={icons.terminal} class="size-4" />
					<Alert.Title>Heads up!</Alert.Title>
					<Alert.Description>
						You can add components to your app using the CLI.
					</Alert.Description>
				</Alert.Root>
				<Alert.Root variant="destructive">
					<Icon icon={icons.circleAlert} class="size-4" />
					<Alert.Title>Error</Alert.Title>
					<Alert.Description>
						Compilation failed. Check your configuration for syntax errors.
					</Alert.Description>
				</Alert.Root>
			</div>
		</section>

		<Separator />

		<!-- Accordion -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Accordion</h2>
			<Accordion.Root type="single" class="w-full max-w-lg">
				<Accordion.Item value="item-1">
					<Accordion.Trigger>What is ESPHome?</Accordion.Trigger>
					<Accordion.Content>
						ESPHome is a system to control your ESP8266/ESP32/RP2040 by simple yet powerful
						configuration files and control them remotely through Home Automation systems.
					</Accordion.Content>
				</Accordion.Item>
				<Accordion.Item value="item-2">
					<Accordion.Trigger>How do I install it?</Accordion.Trigger>
					<Accordion.Content>
						You can install ESPHome via pip, Docker, or as a Home Assistant add-on. The simplest
						method is through the Home Assistant add-on store.
					</Accordion.Content>
				</Accordion.Item>
				<Accordion.Item value="item-3">
					<Accordion.Trigger>Which boards are supported?</Accordion.Trigger>
					<Accordion.Content>
						ESPHome supports ESP8266, ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6, and RP2040
						based boards.
					</Accordion.Content>
				</Accordion.Item>
			</Accordion.Root>
		</section>

		<Separator />

		<!-- Tabs -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Tabs</h2>
			<Tabs.Root value="account" class="max-w-lg">
				<Tabs.List>
					<Tabs.Trigger value="account">Account</Tabs.Trigger>
					<Tabs.Trigger value="password">Password</Tabs.Trigger>
				</Tabs.List>
				<Tabs.Content value="account">
					<Card.Root>
						<Card.Header>
							<Card.Title>Account</Card.Title>
							<Card.Description>Make changes to your account here.</Card.Description>
						</Card.Header>
						<Card.Content class="grid gap-4">
							<div class="grid gap-2">
								<Label for="tab-name">Name</Label>
								<Input id="tab-name" value="Paulus Schoutsen" />
							</div>
							<div class="grid gap-2">
								<Label for="tab-username">Username</Label>
								<Input id="tab-username" value="@balloob" />
							</div>
						</Card.Content>
						<Card.Footer>
							<Button>Save changes</Button>
						</Card.Footer>
					</Card.Root>
				</Tabs.Content>
				<Tabs.Content value="password">
					<Card.Root>
						<Card.Header>
							<Card.Title>Password</Card.Title>
							<Card.Description>Change your password here.</Card.Description>
						</Card.Header>
						<Card.Content class="grid gap-4">
							<div class="grid gap-2">
								<Label for="tab-current">Current password</Label>
								<Input id="tab-current" type="password" />
							</div>
							<div class="grid gap-2">
								<Label for="tab-new">New password</Label>
								<Input id="tab-new" type="password" />
							</div>
						</Card.Content>
						<Card.Footer>
							<Button>Save password</Button>
						</Card.Footer>
					</Card.Root>
				</Tabs.Content>
			</Tabs.Root>
		</section>

		<Separator />

		<!-- Table -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Table</h2>
			<div class="rounded-md border border-border">
				<Table.Root>
					<Table.Header>
						<Table.Row>
							<Table.Head>Device</Table.Head>
							<Table.Head>Board</Table.Head>
							<Table.Head>Status</Table.Head>
							<Table.Head class="text-right">Firmware</Table.Head>
						</Table.Row>
					</Table.Header>
					<Table.Body>
						{#each [{ device: 'Living Room Sensor', board: 'ESP32-S3', status: 'Online', firmware: '2024.9.2' }, { device: 'Kitchen Display', board: 'ESP32', status: 'Online', firmware: '2024.9.1' }, { device: 'Garage Door', board: 'ESP8266', status: 'Offline', firmware: '2024.8.3' }, { device: 'Garden Watering', board: 'ESP32-C3', status: 'Online', firmware: '2024.9.2' }] as row (row.device)}
							<Table.Row>
								<Table.Cell class="font-medium">{row.device}</Table.Cell>
								<Table.Cell>{row.board}</Table.Cell>
								<Table.Cell>
									{#if row.status === 'Online'}
										<Badge variant="secondary" class="bg-success/10 text-success">Online</Badge>
									{:else}
										<Badge variant="secondary" class="bg-destructive/10 text-destructive"
											>Offline</Badge
										>
									{/if}
								</Table.Cell>
								<Table.Cell class="text-right font-mono text-sm">{row.firmware}</Table.Cell>
							</Table.Row>
						{/each}
					</Table.Body>
				</Table.Root>
			</div>
		</section>

		<Separator />

		<!-- Avatars -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Avatar</h2>
			<div class="flex items-center gap-4">
				<Avatar.Root class="size-10">
					<Avatar.Image src="https://github.com/shadcn.png" alt="@shadcn" />
					<Avatar.Fallback>CN</Avatar.Fallback>
				</Avatar.Root>
				<Avatar.Root class="size-10">
					<Avatar.Fallback>PS</Avatar.Fallback>
				</Avatar.Root>
				<Avatar.Root class="size-10">
					<Avatar.Fallback><Icon icon={icons.user} class="size-4" /></Avatar.Fallback>
				</Avatar.Root>
			</div>
		</section>

		<Separator />

		<!-- Progress, Spinner, Skeleton -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Progress, spinner, skeleton</h2>
			<div class="grid max-w-md gap-6">
				<div class="grid gap-2">
					<div class="flex items-center justify-between">
						<Label>Progress — {progressValue}%</Label>
						<div class="flex gap-1">
							<Button
								variant="outline"
								size="sm"
								onclick={() => (progressValue = Math.max(0, progressValue - 10))}
							>
								-10
							</Button>
							<Button
								variant="outline"
								size="sm"
								onclick={() => (progressValue = Math.min(100, progressValue + 10))}
							>
								+10
							</Button>
						</div>
					</div>
					<Progress value={progressValue} />
				</div>

				<div class="grid gap-2">
					<Label>Spinner</Label>
					<div class="flex items-center gap-3">
						<Spinner class="size-4" />
						<Spinner class="size-6" />
						<Spinner class="size-8" />
					</div>
				</div>

				<div class="grid gap-2">
					<Label>Skeleton</Label>
					<div class="flex items-center gap-4">
						<Skeleton class="size-12 rounded-full" />
						<div class="space-y-2">
							<Skeleton class="h-4 w-[250px]" />
							<Skeleton class="h-4 w-[200px]" />
						</div>
					</div>
				</div>
			</div>
		</section>

		<Separator />

		<!-- Dialog -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Dialog</h2>
			<div class="flex flex-wrap gap-3">
				<Dialog.Root>
					<Dialog.Trigger>
						{#snippet child({ props })}
							<Button variant="outline" {...props}>Open dialog</Button>
						{/snippet}
					</Dialog.Trigger>
					<Dialog.Content>
						<Dialog.Header>
							<Dialog.Title>Edit device</Dialog.Title>
							<Dialog.Description>
								Make changes to your device configuration here.
							</Dialog.Description>
						</Dialog.Header>
						<div class="grid gap-4 py-4">
							<div class="grid gap-2">
								<Label for="dialog-name">Device name</Label>
								<Input id="dialog-name" value="Living Room Sensor" />
							</div>
							<div class="grid gap-2">
								<Label for="dialog-board">Board</Label>
								<Input id="dialog-board" value="ESP32-S3" />
							</div>
						</div>
						<Dialog.Footer>
							<Dialog.Close>
								{#snippet child({ props })}
									<Button variant="outline" {...props}>Cancel</Button>
								{/snippet}
							</Dialog.Close>
							<Button>Save changes</Button>
						</Dialog.Footer>
					</Dialog.Content>
				</Dialog.Root>

				<!-- Alert Dialog -->
				<AlertDialog.Root>
					<AlertDialog.Trigger>
						{#snippet child({ props })}
							<Button variant="destructive" {...props}>Delete device</Button>
						{/snippet}
					</AlertDialog.Trigger>
					<AlertDialog.Content>
						<AlertDialog.Header>
							<AlertDialog.Title>Are you sure?</AlertDialog.Title>
							<AlertDialog.Description>
								This action cannot be undone. This will permanently delete the device and remove its
								configuration.
							</AlertDialog.Description>
						</AlertDialog.Header>
						<AlertDialog.Footer>
							<AlertDialog.Cancel>Cancel</AlertDialog.Cancel>
							<AlertDialog.Action>Delete</AlertDialog.Action>
						</AlertDialog.Footer>
					</AlertDialog.Content>
				</AlertDialog.Root>

				<!-- Sheet -->
				<Sheet.Root>
					<Sheet.Trigger>
						{#snippet child({ props })}
							<Button variant="outline" {...props}>Open sheet</Button>
						{/snippet}
					</Sheet.Trigger>
					<Sheet.Content>
						<Sheet.Header>
							<Sheet.Title>Device settings</Sheet.Title>
							<Sheet.Description>
								Configure your device settings. Click save when you're done.
							</Sheet.Description>
						</Sheet.Header>
						<div class="grid gap-4 py-4">
							<div class="grid gap-2">
								<Label for="sheet-name">Name</Label>
								<Input id="sheet-name" value="Bedroom Presence" />
							</div>
							<div class="grid gap-2">
								<Label for="sheet-wifi">Wi-Fi SSID</Label>
								<Input id="sheet-wifi" value="HomeNetwork" />
							</div>
						</div>
						<Sheet.Footer>
							<Sheet.Close>
								{#snippet child({ props })}
									<Button variant="outline" {...props}>Cancel</Button>
								{/snippet}
							</Sheet.Close>
							<Button>Save changes</Button>
						</Sheet.Footer>
					</Sheet.Content>
				</Sheet.Root>
			</div>
		</section>

		<Separator />

		<!-- Dropdown Menu -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Dropdown menu</h2>
			<DropdownMenu.Root>
				<DropdownMenu.Trigger>
					{#snippet child({ props })}
						<Button variant="outline" {...props}>
							<Icon icon={icons.settings} class="size-4" />
							Options
						</Button>
					{/snippet}
				</DropdownMenu.Trigger>
				<DropdownMenu.Content class="w-48">
					<DropdownMenu.Item><Icon icon={icons.user} class="size-4" />Profile</DropdownMenu.Item>
					<DropdownMenu.Item><Icon icon={icons.settings} class="size-4" />Settings</DropdownMenu.Item>
					<DropdownMenu.Item><Icon icon={icons.bell} class="size-4" />Notifications</DropdownMenu.Item>
					<DropdownMenu.Separator />
					<DropdownMenu.Item><Icon icon={icons.copy} class="size-4" />Duplicate</DropdownMenu.Item>
					<DropdownMenu.Separator />
					<DropdownMenu.Item class="text-destructive">
						<Icon icon={icons.trash} class="size-4" />Delete
					</DropdownMenu.Item>
				</DropdownMenu.Content>
			</DropdownMenu.Root>
		</section>

		<Separator />

		<!-- Tooltip & Popover & Hover Card -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Tooltip, popover, hover card</h2>
			<div class="flex flex-wrap gap-3">
				<Tooltip.Provider>
					<Tooltip.Root>
						<Tooltip.Trigger>
							{#snippet child({ props })}
								<Button variant="outline" size="icon" {...props}>
									<Icon icon={icons.plus} class="size-4" />
								</Button>
							{/snippet}
						</Tooltip.Trigger>
						<Tooltip.Content>
							<p>Add a new device</p>
						</Tooltip.Content>
					</Tooltip.Root>
				</Tooltip.Provider>

				<Popover.Root>
					<Popover.Trigger>
						{#snippet child({ props })}
							<Button variant="outline" {...props}>Open popover</Button>
						{/snippet}
					</Popover.Trigger>
					<Popover.Content class="w-80">
						<div class="grid gap-4">
							<div>
								<h4 class="font-medium leading-none">Dimensions</h4>
								<p class="mt-1 text-sm text-muted-foreground">Set the dimensions for the widget.</p>
							</div>
							<div class="grid gap-2">
								<div class="grid grid-cols-3 items-center gap-4">
									<Label for="pop-width">Width</Label>
									<Input id="pop-width" value="100%" class="col-span-2" />
								</div>
								<div class="grid grid-cols-3 items-center gap-4">
									<Label for="pop-height">Height</Label>
									<Input id="pop-height" value="25px" class="col-span-2" />
								</div>
							</div>
						</div>
					</Popover.Content>
				</Popover.Root>

				<HoverCard.Root>
					<HoverCard.Trigger>
						{#snippet child({ props })}
							<Button variant="link" {...props}>@esphome</Button>
						{/snippet}
					</HoverCard.Trigger>
					<HoverCard.Content class="w-80">
						<div class="flex gap-4">
							<Avatar.Root class="size-10">
								<Avatar.Fallback>ES</Avatar.Fallback>
							</Avatar.Root>
							<div class="space-y-1">
								<h4 class="text-sm font-semibold">ESPHome</h4>
								<p class="text-sm text-muted-foreground">
									Open-source firmware for microcontrollers. Managed by the Open Home Foundation.
								</p>
							</div>
						</div>
					</HoverCard.Content>
				</HoverCard.Root>
			</div>
		</section>

		<Separator />

		<!-- Breadcrumb -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Breadcrumb</h2>
			<Breadcrumb.Root>
				<Breadcrumb.List>
					<Breadcrumb.Item>
						<Breadcrumb.Link href="/">Home</Breadcrumb.Link>
					</Breadcrumb.Item>
					<Breadcrumb.Separator />
					<Breadcrumb.Item>
						<Breadcrumb.Link href="/kitchen-sink">Components</Breadcrumb.Link>
					</Breadcrumb.Item>
					<Breadcrumb.Separator />
					<Breadcrumb.Item>
						<Breadcrumb.Page>Breadcrumb</Breadcrumb.Page>
					</Breadcrumb.Item>
				</Breadcrumb.List>
			</Breadcrumb.Root>
		</section>

		<Separator />

		<!-- Collapsible -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Collapsible</h2>
			<Collapsible.Root bind:open={collapsibleOpen} class="max-w-sm space-y-2">
				<div class="flex items-center justify-between">
					<h4 class="text-sm font-semibold">3 starred repositories</h4>
					<Collapsible.Trigger>
						{#snippet child({ props })}
							<Button variant="ghost" size="sm" {...props}>
								<Icon icon={icons.chevronsUpDown} class="size-4" />
								<span class="sr-only">Toggle</span>
							</Button>
						{/snippet}
					</Collapsible.Trigger>
				</div>
				<div class="rounded-md border border-border px-4 py-2 font-mono text-sm">
					esphome/esphome
				</div>
				<Collapsible.Content class="space-y-2">
					<div class="rounded-md border border-border px-4 py-2 font-mono text-sm">
						esphome/firmware
					</div>
					<div class="rounded-md border border-border px-4 py-2 font-mono text-sm">
						esphome/dashboard
					</div>
				</Collapsible.Content>
			</Collapsible.Root>
		</section>

		<Separator />

		<!-- Sonner / Toast -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Toast (sonner)</h2>
			<div class="flex flex-wrap gap-3">
				<Button
					variant="outline"
					onclick={() => toast('Device added', { description: 'Living Room Sensor has been created.' })}
				>
					Default toast
				</Button>
				<Button
					variant="outline"
					onclick={() => toast.success('Build complete', { description: 'Firmware compiled successfully.' })}
				>
					Success toast
				</Button>
				<Button
					variant="outline"
					onclick={() => toast.error('Build failed', { description: 'Check your configuration for errors.' })}
				>
					Error toast
				</Button>
			</div>
		</section>

		<Separator />

		<!-- Separator showcase -->
		<section class="space-y-4">
			<h2 class="text-2xl font-semibold">Separator</h2>
			<div class="max-w-sm">
				<div>
					<h4 class="text-sm font-medium leading-none">ESPHome Builder</h4>
					<p class="mt-1 text-sm text-muted-foreground">An open-source device configuration tool.</p>
				</div>
				<Separator class="my-4" />
				<div class="flex h-5 items-center gap-4 text-sm">
					<span>Docs</span>
					<Separator orientation="vertical" />
					<span>Source</span>
					<Separator orientation="vertical" />
					<span>Support</span>
				</div>
			</div>
		</section>

		<!-- Footer spacing -->
		<div class="h-10"></div>
	</main>
</div>

<style>
	/* Apply font picker selections via CSS custom properties */
	div[style*='--font-body'] {
		font-family: var(--font-body);
	}
	div[style*='--font-body'] :global(h1),
	div[style*='--font-body'] :global(h2),
	div[style*='--font-body'] :global(h3),
	div[style*='--font-body'] :global(h4),
	div[style*='--font-body'] :global([data-slot='card-title']),
	div[style*='--font-body'] :global([data-slot='alert-title']),
	div[style*='--font-body'] :global([data-slot='dialog-title']),
	div[style*='--font-body'] :global([data-slot='sheet-title']),
	div[style*='--font-body'] :global([data-slot='alert-dialog-title']) {
		font-family: var(--font-heading);
	}
	div[style*='--font-body'] :global(code),
	div[style*='--font-body'] :global(kbd),
	div[style*='--font-body'] :global(samp),
	div[style*='--font-body'] :global(pre),
	div[style*='--font-body'] :global(.font-mono) {
		font-family: var(--font-mono);
	}

	/* Card style variants */
	div[data-card-style='bordered'] :global([data-slot='card']) {
		box-shadow: none;
		border-width: 1px;
	}
	div[data-card-style='elevated'] :global([data-slot='card']) {
		border-color: transparent;
		box-shadow:
			0 1px 3px 0 rgb(0 0 0 / 0.1),
			0 1px 2px -1px rgb(0 0 0 / 0.1);
	}
	div[data-card-style='flat'] :global([data-slot='card']) {
		border-color: transparent;
		box-shadow: none;
		background-color: var(--muted);
	}
</style>
