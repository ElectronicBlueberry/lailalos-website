<script setup lang="ts">
const slug = toSlug(useRoute().params.slug);

const { data: post } = await useAsyncData(`post-${slug}`, async () => {
	return queryCollection("posts").path(slug).select("body").first();
});
</script>

<template>
	<PostPage>
		<ContentDisplay v-if="post" :content="post" />
	</PostPage>
</template>
