<script lang="ts">
	import { SvelteSet } from 'svelte/reactivity';
	import { Button } from '$lib/components/ui/button';
	import * as DropdownMenu from '$lib/components/ui/dropdown-menu';
	import { toggleMode, mode } from 'mode-watcher';
	import PlusIcon from '@lucide/svelte/icons/plus';
	import SunIcon from '@lucide/svelte/icons/sun';
	import MoonIcon from '@lucide/svelte/icons/moon';
	import SearchIcon from '@lucide/svelte/icons/search';
	import ListFilterIcon from '@lucide/svelte/icons/list-filter';
	import ChevronDownIcon from '@lucide/svelte/icons/chevron-down';
	import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
	import CheckIcon from '@lucide/svelte/icons/check';
	import CircleAlertIcon from '@lucide/svelte/icons/circle-alert';
	import RefreshCwIcon from '@lucide/svelte/icons/refresh-cw';
	import ExternalLinkIcon from '@lucide/svelte/icons/external-link';
	import PencilIcon from '@lucide/svelte/icons/pencil';
	import MoreVerticalIcon from '@lucide/svelte/icons/more-vertical';
	import ArrowDownIcon from '@lucide/svelte/icons/arrow-down';
	import ArrowUpIcon from '@lucide/svelte/icons/arrow-up';
	import ArrowUpDownIcon from '@lucide/svelte/icons/arrow-up-down';
	import HomeIcon from '@lucide/svelte/icons/home';

	type DeviceStatus = 'online' | 'offline';

	type Device = {
		id: string;
		name: string;
		model: string;
		status?: DeviceStatus;
		updateAvailable?: boolean;
		filename: string;
		canOpen?: boolean;
	};

	const myDevices: Device[] = [
		{
			id: 'bathroom-env',
			name: 'Bathroom Environmental Sensor',
			model: 'Apollo AIR-1',
			status: 'online',
			filename: 'apollo-msr-2-2b7004.yaml',
			canOpen: true
		},
		{
			id: 'bedroom-presence',
			name: 'Bedroom Presence Sensor',
			model: 'Apollo MTR-1',
			status: 'online',
			filename: 'bedroom-presence-sensor.yaml',
			canOpen: true
		},
		{
			id: 'bibo',
			name: 'Bibo',
			model: 'Nabu Casa Home Assistant Voice PE',
			status: 'online',
			updateAvailable: true,
			filename: 'ha-voice-8mb-e3f0cc.yaml',
			canOpen: false
		},
		{
			id: 'living-room-env',
			name: 'Living Room Environmental Sensor',
			model: 'Apollo AIR-1',
			status: 'online',
			filename: 'living-room-air-quality-sensor.yaml',
			canOpen: true
		},
		{
			id: 'living-room-presence',
			name: 'Living Room Presence Sensor',
			model: 'Apollo MTR-1',
			status: 'online',
			updateAvailable: true,
			filename: 'apollo-mtr-1-c6585c.yaml',
			canOpen: true
		},
		{
			id: 'makery',
			name: 'Makery Vindriktning',
			model: '',
			status: 'offline',
			filename: 'makery-vindriktning.yaml',
			canOpen: true
		},
		{
			id: 'weatherman',
			name: 'Weatherman',
			model: '',
			status: 'online',
			filename: 'apollo-msr-2-2b7004.yaml',
			canOpen: false
		}
	];

	let search = $state('');
	let myDevicesOpen = $state(true);
	let sortBy = $state<'Name' | 'Status' | 'File'>('Name');
	let sortDir = $state<'asc' | 'desc'>('asc');
	const filters = new SvelteSet<'online' | 'offline' | 'updates'>();

	function toggleFilter(f: 'online' | 'offline' | 'updates') {
		if (filters.has(f)) filters.delete(f);
		else filters.add(f);
	}

	function toggleSort(col: 'Name' | 'Status' | 'File') {
		if (sortBy === col) sortDir = sortDir === 'asc' ? 'desc' : 'asc';
		else {
			sortBy = col;
			sortDir = 'asc';
		}
	}

	function matchesSearch(name: string, model: string, filename: string) {
		const q = search.toLowerCase();
		return (
			!q ||
			name.toLowerCase().includes(q) ||
			model.toLowerCase().includes(q) ||
			filename.toLowerCase().includes(q)
		);
	}

	function sortDevices(devices: Device[]) {
		return [...devices].sort((a, b) => {
			let cmp = 0;
			if (sortBy === 'Name') cmp = a.name.localeCompare(b.name);
			else if (sortBy === 'Status') cmp = (a.status ?? '').localeCompare(b.status ?? '');
			else if (sortBy === 'File') cmp = a.filename.localeCompare(b.filename);
			return sortDir === 'asc' ? cmp : -cmp;
		});
	}

	const filteredMyDevices = $derived(
		sortDevices(
			myDevices.filter((d) => {
				if (!matchesSearch(d.name, d.model, d.filename)) return false;
				if (filters.has('online') && d.status !== 'online') return false;
				if (filters.has('offline') && d.status !== 'offline') return false;
				if (filters.has('updates') && !d.updateAvailable) return false;
				return true;
			})
		)
	);

	const totalCount = $derived(myDevices.length);
</script>

<div class="flex min-h-screen flex-col overflow-x-hidden bg-background">
	<div class="flex flex-1 flex-col overflow-x-hidden">
		<!-- Header -->
		<header class="flex items-center justify-between px-6 py-4">
			<div class="flex items-center gap-3">
				<div class="flex size-9 items-center justify-center rounded-lg bg-sky-500 text-white">
					<HomeIcon class="size-5" />
				</div>
				<span class="text-lg font-semibold">ESPHome</span>
			</div>
			<div class="flex items-center gap-2">
				<Button class="gap-2 bg-sky-500 text-white hover:bg-sky-600">
					<PlusIcon class="size-4" />
					Create device
				</Button>
				<Button variant="ghost" size="icon">
					<MoreVerticalIcon class="size-4" />
				</Button>
			</div>
		</header>

		<!-- Toolbar -->
		<div class="flex min-w-0 items-center gap-2 px-6 py-3">
			<DropdownMenu.Root>
				<DropdownMenu.Trigger>
					{#snippet child({ props })}
						<Button
							variant={filters.size > 0 ? 'secondary' : 'outline'}
							size="sm"
							class="gap-1.5"
							{...props}
						>
							<ListFilterIcon class="size-3.5" />
							Filters{filters.size > 0 ? ` (${filters.size})` : ''}
							<ChevronDownIcon class="size-3" />
						</Button>
					{/snippet}
				</DropdownMenu.Trigger>
				<DropdownMenu.Content>
					<DropdownMenu.Item onclick={() => toggleFilter('online')} class="gap-2">
						{#if filters.has('online')}<CheckIcon class="size-3.5" />{:else}<span
								class="inline-block size-3.5"
							></span>{/if}
						Online only
					</DropdownMenu.Item>
					<DropdownMenu.Item onclick={() => toggleFilter('offline')} class="gap-2">
						{#if filters.has('offline')}<CheckIcon class="size-3.5" />{:else}<span
								class="inline-block size-3.5"
							></span>{/if}
						Offline only
					</DropdownMenu.Item>
					<DropdownMenu.Item onclick={() => toggleFilter('updates')} class="gap-2">
						{#if filters.has('updates')}<CheckIcon class="size-3.5" />{:else}<span
								class="inline-block size-3.5"
							></span>{/if}
						Has updates
					</DropdownMenu.Item>
					{#if filters.size > 0}
						<DropdownMenu.Separator />
						<DropdownMenu.Item onclick={() => filters.clear()}>Clear filters</DropdownMenu.Item>
					{/if}
				</DropdownMenu.Content>
			</DropdownMenu.Root>

			<div class="relative flex-1">
				<SearchIcon
					class="pointer-events-none absolute top-1/2 left-3 size-4 -translate-y-1/2 text-muted-foreground"
				/>
				<input
					bind:value={search}
					type="search"
					placeholder="Search {totalCount} devices"
					class="h-9 w-full rounded-md border border-border bg-card py-2 pr-4 pl-9 text-sm text-foreground placeholder:text-muted-foreground focus:ring-2 focus:ring-ring focus:outline-none"
				/>
			</div>
		</div>

		<!-- Content: single grid, all rows are direct children -->
		<div
			class="grid flex-1 auto-rows-min grid-cols-[minmax(0,2fr)_minmax(0,1fr)_minmax(0,2fr)_minmax(0,1fr)] overflow-auto"
		>
			<!-- Table header -->
			<div
				class="col-span-4 grid grid-cols-subgrid px-6 py-2 text-sm font-medium text-muted-foreground"
			>
				<button
					onclick={() => toggleSort('Name')}
					class="flex items-center gap-1 transition-colors hover:text-foreground"
				>
					Name
					{#if sortBy === 'Name'}{#if sortDir === 'asc'}<ArrowDownIcon
								class="size-3"
							/>{:else}<ArrowUpIcon class="size-3" />{/if}{:else}<ArrowUpDownIcon
							class="size-3 opacity-40"
						/>{/if}
				</button>
				<button
					onclick={() => toggleSort('Status')}
					class="flex items-center gap-1 transition-colors hover:text-foreground"
				>
					Status
					{#if sortBy === 'Status'}{#if sortDir === 'asc'}<ArrowDownIcon
								class="size-3"
							/>{:else}<ArrowUpIcon class="size-3" />{/if}{:else}<ArrowUpDownIcon
							class="size-3 opacity-40"
						/>{/if}
				</button>
				<button
					onclick={() => toggleSort('File')}
					class="flex items-center gap-1 transition-colors hover:text-foreground"
				>
					File name
					{#if sortBy === 'File'}{#if sortDir === 'asc'}<ArrowDownIcon
								class="size-3"
							/>{:else}<ArrowUpIcon class="size-3" />{/if}{:else}<ArrowUpDownIcon
							class="size-3 opacity-40"
						/>{/if}
				</button>
				<div></div>
			</div>

			<!-- Your devices heading -->
			<button
				onclick={() => (myDevicesOpen = !myDevicesOpen)}
				class="col-span-4 flex items-center gap-2 px-6 py-3 text-left text-base font-medium text-sky-600 transition-colors hover:bg-muted/50"
			>
				{#if myDevicesOpen}<ChevronDownIcon class="size-4 shrink-0" />{:else}<ChevronRightIcon
						class="size-4 shrink-0"
					/>{/if}
				Your devices
			</button>

			{#each filteredMyDevices as device (device.id)}
				<div
					class="col-span-4 grid grid-cols-subgrid items-center border-t border-border px-6 py-3 transition-colors hover:bg-muted/30"
					class:hidden={!myDevicesOpen}
				>
					<div class="min-w-0">
						<div class="min-w-0">
							<p class="truncate text-base font-medium">{device.name}</p>
							{#if device.model}<p class="truncate text-sm text-muted-foreground">
									{device.model}
								</p>{/if}
						</div>
					</div>
					<div class="flex flex-col gap-0.5">
						{#if device.status === 'online'}
							<span class="flex items-center gap-1.5 text-base text-green-600"
								><CheckIcon class="size-3.5" />Online</span
							>
						{:else}
							<span class="flex items-center gap-1.5 text-base text-red-500"
								><CircleAlertIcon class="size-3.5" />Offline</span
							>
						{/if}
						{#if device.updateAvailable}
							<span class="flex items-center gap-1.5 text-sm text-muted-foreground"
								><RefreshCwIcon class="size-3" />Update available</span
							>
						{/if}
					</div>
					<div class="truncate font-mono text-sm text-muted-foreground">{device.filename}</div>
					<div class="flex items-center justify-end">
						<Button
							variant="ghost"
							size="icon"
							class="size-8 text-muted-foreground {device.canOpen ? '' : 'invisible'}"
						>
							<ExternalLinkIcon class="size-4" />
						</Button>
						<Button variant="ghost" size="icon" class="size-8 text-muted-foreground">
							<PencilIcon class="size-4" />
						</Button>
						<DropdownMenu.Root>
							<DropdownMenu.Trigger>
								{#snippet child({ props })}
									<Button
										variant="ghost"
										size="icon"
										class="size-8 text-muted-foreground"
										{...props}
									>
										<MoreVerticalIcon class="size-4" />
									</Button>
								{/snippet}
							</DropdownMenu.Trigger>
							<DropdownMenu.Content align="end">
								<DropdownMenu.Item>Logs</DropdownMenu.Item>
								<DropdownMenu.Item>Install</DropdownMenu.Item>
								<DropdownMenu.Item>Rename</DropdownMenu.Item>
								<DropdownMenu.Item class="text-destructive">Delete</DropdownMenu.Item>
							</DropdownMenu.Content>
						</DropdownMenu.Root>
					</div>
				</div>
			{/each}
		</div>

		<!-- Footer -->
		<footer class="flex items-center justify-between px-6 py-3 text-sm text-muted-foreground">
			<span>
				ESPHome is a project by Open Home Foundation |
				<a href="https://esphome.io/guides/supporters.html" class="underline hover:text-foreground"
					>Fund development</a
				>
				|
				<a href="https://esphome.io/changelog/2024.9.0.html" class="underline hover:text-foreground"
					>2024.9.2 Documentation</a
				>
			</span>
			<Button variant="ghost" size="icon" onclick={toggleMode} aria-label="Toggle theme">
				{#if mode.current === 'dark'}
					<SunIcon class="size-4" />
				{:else}
					<MoonIcon class="size-4" />
				{/if}
			</Button>
		</footer>
	</div>
</div>
