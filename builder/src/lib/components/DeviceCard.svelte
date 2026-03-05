<script lang="ts">
	import * as DropdownMenu from '$lib/components/ui/dropdown-menu';
	import { Button } from '$lib/components/ui/button';
	import { Checkbox } from '$lib/components/ui/checkbox';
	import { goto } from '$app/navigation';
	import RefreshCwIcon from '@lucide/svelte/icons/refresh-cw';
	import ExternalLinkIcon from '@lucide/svelte/icons/external-link';
	import PencilIcon from '@lucide/svelte/icons/pencil';
	import ListIcon from '@lucide/svelte/icons/list';
	import MoreVerticalIcon from '@lucide/svelte/icons/more-vertical';

	type Device = {
		name: string;
		yaml: string;
		online: boolean;
	};

	type Props = {
		device: Device;
		view: 'grid' | 'list';
		selectionMode: boolean;
		isSelected: boolean;
		onToggleSelect: () => void;
	};

	let { device, view, selectionMode, isSelected, onToggleSelect }: Props = $props();
</script>

<div
	class="relative flex {view === 'list'
		? 'flex-row items-center'
		: 'flex-col'} overflow-hidden rounded-lg border bg-card text-card-foreground transition-colors {isSelected
		? 'border-primary'
		: 'border-border'}"
>
	<div class="flex flex-1 items-center gap-3 {view === 'list' ? 'p-3' : 'p-4 pb-2'}">
		{#if selectionMode}
			<Checkbox checked={isSelected} onCheckedChange={onToggleSelect} />
		{/if}
		<button class="flex flex-1 items-center gap-2 text-left transition-opacity hover:opacity-80">
			<div class="flex min-w-0 flex-1 flex-col">
				<p class="text-sm font-medium">{device.name}</p>
				<p class="font-mono text-xs text-muted-foreground">{device.yaml}</p>
			</div>
			<span class="shrink-0 text-xs {device.online ? 'text-green-500' : 'text-muted-foreground'}">
				{device.online ? 'Online' : 'Offline'}
			</span>
		</button>
	</div>

	<!-- Actions -->
	<div
		class={view === 'list'
			? 'flex items-center border-l border-border px-2'
			: 'flex items-center px-2 pb-1'}
	>
		<Button variant="ghost" size="sm" class="gap-1.5 text-muted-foreground">
			<RefreshCwIcon class="size-4" />
			Update
		</Button>
		<Button
			variant="ghost"
			size="sm"
			class="gap-1.5 text-muted-foreground"
			onclick={() => goto(`/device/${encodeURIComponent(device.name)}`)}
		>
			<PencilIcon class="size-4" />
			Edit
		</Button>
		<Button variant="ghost" size="sm" class="gap-1.5 text-muted-foreground">
			<ListIcon class="size-4" />
			Logs
		</Button>
		<Button variant="ghost" size="sm" class="gap-1.5 text-muted-foreground">
			<ExternalLinkIcon class="size-4" />
			Visit
		</Button>
		<DropdownMenu.Root>
			<DropdownMenu.Trigger>
				{#snippet child({ props })}
					<Button
						variant="ghost"
						size="icon"
						class="ml-auto size-8 text-muted-foreground"
						{...props}
					>
						<MoreVerticalIcon class="size-4" />
					</Button>
				{/snippet}
			</DropdownMenu.Trigger>
			<DropdownMenu.Content align="end">
				<DropdownMenu.Item>Rename</DropdownMenu.Item>
				<DropdownMenu.Separator />
				<DropdownMenu.Item class="text-destructive">Delete</DropdownMenu.Item>
			</DropdownMenu.Content>
		</DropdownMenu.Root>
	</div>
</div>
