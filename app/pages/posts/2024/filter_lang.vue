<script setup lang="ts">
import languageDefinition from "~/assets/json/filterLangLanguageDefinition.json?raw";
import { Language, Compiler } from "@transdb-de/filter-lang";
import { watchDebounced } from "@vueuse/core";

const outputQuery = ref("");

const language = new Language(JSON.parse(languageDefinition));
const inputQuery = ref("");

const details = computed(() => language.liveParse(inputQuery.value));

function JsonStringifyReplacer(_key: string | number, value: unknown) {
	if (value instanceof RegExp) {
		return value.toString();
	} else {
		return value;
	}
}

watchDebounced(
	inputQuery,
	() => {
		const parsed = language.parse(inputQuery.value);
		const query = Compiler.compileToMongoDB(parsed, undefined, undefined, {
			type: "Point",
			coordinates: [0, 0],
		});
		outputQuery.value = JSON.stringify(query, JsonStringifyReplacer, 2);
	},
	{ debounce: 200, maxWait: 800 },
);
</script>

<template>
	<PostPage>
		<TextBox>
			<DecoratedHeading is="h1" size="m">Filter Lang Demo</DecoratedHeading>

			<p>
				This is a demo of the package "filter-lang" used in the admin panel of
				<a href="https://transdb.de/" target="_blank">trans*db</a> to manage the
				stored documents. It's running fully in the browser. Input something to
				generate an example query. Try typing "support:linux, mac" or
				"published-at:01.03.24", or chaining multiple queries with a space.
			</p>

			<div class="demo">
				<FilterField
					v-model="inputQuery"
					:autocomplete="details.autocomplete"
				/>

				<div>
					<DecoratedHeading is="h2" size="s" separator>
						Resulting MongoDB query
					</DecoratedHeading>
					<pre>{{ outputQuery || "input something to generate query" }}</pre>
				</div>

				<details>
					<summary>Language Definition</summary>
					<pre>{{ languageDefinition }}</pre>
				</details>
			</div>
		</TextBox>
	</PostPage>
</template>

<style lang="postcss" scoped>
summary {
	cursor: pointer;
}

.demo {
	display: flex;
	flex-direction: column;
	gap: var(--spacing-4);
}

p {
	margin-bottom: var(--spacing-2);
}
</style>
