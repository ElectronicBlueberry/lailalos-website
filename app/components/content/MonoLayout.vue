<script setup lang="ts">
import { useElementSize, watchImmediate } from "@vueuse/core";

const props = defineProps<{
	text: string;
}>();

const testGlyph = useTemplateRef("test-glyph");

const { width: charWidth } = useElementSize(testGlyph);

const widthTester = useTemplateRef("width-tester");

const { width: availableWidth } = useElementSize(widthTester);

const lineLength = computed(() =>
	Math.floor(availableWidth.value / charWidth.value),
);

const layouted = ref("");

onMounted(() => {
	const output = useMonoglyph(() => props.text, lineLength);
	watchImmediate(
		() => output.value,
		() => (layouted.value = output.value),
	);
});
</script>

<template>
	<pre ref="test-glyph" class="test-glyph">A</pre>
	<div ref="width-tester" class="width-tester" />
	<div class="content-wrapper">
		<pre class="content">{{ layouted }}</pre>
	</div>
</template>

<style lang="postcss" scoped>
.mono-layout {
	overflow: hidden;
}

.test-glyph,
.content {
	font-size: 0.9rem;
}

.test-glyph {
	pointer-events: none;
	position: absolute;
	top: -1000px;
}

.width-tester {
	height: 0px;
	align-self: stretch;
}

.content-wrapper {
	width: 0px;
}
</style>
