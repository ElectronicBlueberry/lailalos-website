<script setup lang="ts">
import { v4 as uuid } from "uuid";

const props = defineProps<{
	autocomplete: string[];
}>();

const model = defineModel<string>();

const listboxId = uuid();
const input = useTemplateRef("input");

const showAutocomplete = computed(() => props.autocomplete.length > 0);

function onClickSuggestion(suggestion: string) {
	input.value?.focus();
	model.value = (model.value ?? "") + suggestion;
}

const selectedIndex = ref(-1);

watch(
	() => [props.autocomplete, model.value],
	() => {
		selectedIndex.value = -1;
	},
);

function onArrowUp() {
	if (selectedIndex.value > -1) {
		selectedIndex.value -= 1;
	}
}

function onArrowDown() {
	if (selectedIndex.value < props.autocomplete.length - 1) {
		selectedIndex.value += 1;
	}
}

function onArrowRight() {
	const selectedSuggestion = props.autocomplete[selectedIndex.value];

	if (selectedSuggestion) {
		model.value = (model.value ?? "") + selectedSuggestion;
	}
}

function onEscape() {
	selectedIndex.value = -1;
}
</script>

<template>
	<div class="filter-field">
		<input
			ref="input"
			v-model="model"
			type="text"
			role="combobox"
			placeholder="type something..."
			:aria-controls="showAutocomplete ? listboxId : undefined"
			@keydown.up.prevent="onArrowUp"
			@keydown.down.prevent="onArrowDown"
			@keydown.right="onArrowRight"
			@keydown.enter="onArrowRight"
			@keydown.esc="onEscape"
		/>
		<div v-if="showAutocomplete" :id="listboxId" class="popup" role="listbox">
			<button
				v-for="(suggestion, i) in props.autocomplete"
				:key="i"
				:class="{ selected: selectedIndex === i }"
				tabindex="-1"
				@click="onClickSuggestion(suggestion)"
			>
				<span class="value-preview">{{ model }}</span>
				<span>{{ suggestion }}</span>
			</button>
		</div>
	</div>
</template>

<style lang="postcss" scoped>
.filter-field {
	position: relative;
}

input {
	font-family: inherit;
	width: 100%;
	padding: var(--spacing-1);
	font-size: 1rem;
	border-radius: var(--spacing-1);
	border: 4px solid var(--color-red-400);
	box-shadow: var(--shadow);
	background-color: var(--color-grey-100);
	color: var(--color-purple-900);

	&::placeholder {
		color: var(--color-grey-500);
	}

	&:focus-within:has(+ .popup),
	&:has(+ .popup button:active) {
		border-radius: var(--spacing-1) var(--spacing-1) 0 0;
		border-bottom: 4px solid transparent;
	}

	&:has(+ .popup button:active) {
		outline-width: 4px;
		outline-offset: 4px;
		outline-style: solid;
		outline-color: var(--color-blue-600);
	}
}

.popup {
	position: absolute;
	top: calc(100% - 4px);
	width: 100%;
	display: none;

	flex-direction: column;
	box-shadow: var(--shadow);
	border-radius: 0 0 var(--spacing-1) var(--spacing-1);

	button {
		text-align: left;
		border: 4px solid var(--color-red-400);
		border-top: none;
		border-bottom: none;
		padding: var(--spacing-1);
		font-size: 1rem;
		background-color: var(--color-purple-100);
		cursor: pointer;

		&:hover {
			background-color: var(--color-blue-300);
		}

		&:active,
		&.selected {
			background-color: var(--color-blue-400);
		}

		&:last-child {
			border-bottom: 4px solid var(--color-red-400);
			border-radius: 0 0 var(--spacing-1) var(--spacing-1);
		}
	}
}

.filter-field:has(*:focus, *:active) {
	.popup {
		display: flex;

		.value-preview {
			color: var(--color-grey-600);
		}
	}
}
</style>
