<script lang="ts">
	import { page } from '$app/stores';
	import { goto } from '$app/navigation';
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import { Label } from '$lib/components/ui/label';
	import * as Select from '$lib/components/ui/select';
	import { Separator } from '$lib/components/ui/separator';
	import ArrowLeftIcon from '@lucide/svelte/icons/arrow-left';

	const deviceName = decodeURIComponent($page.params.name);

	const BOARDS: Record<string, string[]> = {
		esp32: ['esp32dev', 'nodemcu-32s', 'esp32-s3-devkitc-1', 'esp32-c3-devkitm-1', 'lolin_s2_mini'],
		esp8266: ['nodemcuv2', 'd1_mini', 'd1_mini_pro', 'esp12e', 'esp01_1m'],
		rp2040: ['rpipicow', 'rpipico']
	};

	let name = $state(deviceName);
	let platform = $state('esp32');
	let board = $state('esp32dev');
	let wifiSsid = $state('');
	let wifiPassword = $state('');

	function onPlatformChange(value: string) {
		platform = value;
		board = BOARDS[value][0];
	}
</script>

<div class="flex min-h-screen flex-col bg-background text-foreground">
	<header class="flex items-center gap-3 border-b border-border px-6 py-2">
		<Button variant="ghost" size="icon" onclick={() => goto('/')} aria-label="Back">
			<ArrowLeftIcon class="size-4" />
		</Button>
		<span class="text-xl font-semibold" style="font-family: 'Figtree', sans-serif;"> ESPHome </span>
		<Separator orientation="vertical" class="h-5" />
		<span class="text-sm text-muted-foreground">{deviceName}</span>
	</header>

	<main class="flex-1 p-6">
		<div class="mx-auto max-w-2xl space-y-8">
			<!-- General -->
			<section class="space-y-4">
				<h2 class="text-sm font-medium text-muted-foreground">General</h2>
				<div class="space-y-1.5">
					<Label for="name">Name</Label>
					<Input id="name" bind:value={name} placeholder="my-device" />
					<p class="text-xs text-muted-foreground">
						Used as the node name and hostname. Lowercase letters, numbers, and hyphens only.
					</p>
				</div>
			</section>

			<!-- Hardware -->
			<section class="space-y-4">
				<h2 class="text-sm font-medium text-muted-foreground">Hardware</h2>
				<div class="grid grid-cols-2 gap-4">
					<div class="space-y-1.5">
						<Label for="platform">Platform</Label>
						<Select.Root type="single" value={platform} onValueChange={onPlatformChange}>
							<Select.Trigger id="platform" class="w-full">
								{platform}
							</Select.Trigger>
							<Select.Content>
								{#each Object.keys(BOARDS) as p (p)}
									<Select.Item value={p}>{p}</Select.Item>
								{/each}
							</Select.Content>
						</Select.Root>
					</div>
					<div class="space-y-1.5">
						<Label for="board">Board</Label>
						<Select.Root type="single" bind:value={board}>
							<Select.Trigger id="board" class="w-full">
								{board}
							</Select.Trigger>
							<Select.Content>
								{#each BOARDS[platform] as b (b)}
									<Select.Item value={b}>{b}</Select.Item>
								{/each}
							</Select.Content>
						</Select.Root>
					</div>
				</div>
			</section>

			<!-- Network -->
			<section class="space-y-4">
				<h2 class="text-sm font-medium text-muted-foreground">Network</h2>
				<div class="space-y-1.5">
					<Label for="ssid">WiFi network</Label>
					<Input id="ssid" bind:value={wifiSsid} placeholder="My Network" />
				</div>
				<div class="space-y-1.5">
					<Label for="password">WiFi password</Label>
					<Input id="password" type="password" bind:value={wifiPassword} placeholder="••••••••" />
				</div>
			</section>

			<!-- Actions -->
			<div class="flex justify-end gap-2">
				<Button variant="outline" onclick={() => goto('/')}>Cancel</Button>
				<Button>Save</Button>
			</div>
		</div>
	</main>
</div>
