<script setup lang="ts">
import { ArrowLeft } from "lucide-vue-next";
</script>

<template>
	<div class="post">
		<ColorButton to="/">
			<ArrowLeft />
			return to all posts
		</ColorButton>

		<slot />
	</div>
</template>

<style lang="postcss" scoped>
.post {
	display: flex;
	flex-direction: column;
	gap: var(--spacing-2);
	margin-top: calc(var(--spacing-2) * -1);
	width: 100%;
	max-width: 800px;
}

.color-button {
	align-self: start;
	margin-left: var(--spacing-2);
}
</style>
