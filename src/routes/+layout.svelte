<script>
	import '@fontsource/courier-prime';
	import '../app.postcss';

	import Header from '#lib/components/Header.svelte';
	import Footer from '#lib/components/Footer.svelte';
	import ScrollToTop from '#lib/components/ScrollToTop.svelte';

	import { browser } from '$app/environment';
	import { injectSpeedInsights } from '@vercel/speed-insights/sveltekit-next';
	// ponytail: @vercel/analytics/sveltekit still imports $app/stores (removed in Kit 3);
	// the generic inject auto-tracks pageviews. Switch back once it ships a Kit 3 entry.
	import { inject } from '@vercel/analytics';

	if (browser) inject({ framework: 'sveltekit' });
	injectSpeedInsights();
</script>

<div class="grain min-h-screen flex flex-col bg-night-900">
	<Header />
	<main class="flex-1">
		<slot />
	</main>
	<Footer />
	<ScrollToTop />
</div>
