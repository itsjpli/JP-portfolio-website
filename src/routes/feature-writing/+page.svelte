<script>
	import data from '$lib/data/feature-writing.json';
	const { outlets } = data;
</script>

<svelte:head>
	<title>Feature Writing - JP Li</title>
</svelte:head>

<div class="container">
	<div class="two-column">
		<!-- Left column: Intro -->
		<div class="intro">
			<p class="intro-small">I write human-driven narratives,</p>
			<h1 class="intro-large">covering US<br />politics and tech</h1>
		</div>

		<!-- Right column: Article list -->
		<div class="article-list">
			{#each outlets as outlet}
				<section class="outlet-section">
					<h2 class="outlet-header">
						<span class="outlet-name-en">{outlet.nameEn}</span>
						<span class="outlet-name-zh" lang="zh">{outlet.nameZh}</span>
					</h2>

					<ul class="articles">
						{#each outlet.articles as article}
							<li class="article-item">
								<div class="article-title-row">
									<a href={article.url} target="_blank" rel="noopener noreferrer" class="article-title" lang="zh">
										{article.titleZh}
									</a>
									{#if article.podcasts && article.podcasts.length > 0}
										<span class="podcast-divider">|</span>
										<a href={article.podcasts[0].url} target="_blank" rel="noopener noreferrer" class="podcast-link">
											<svg aria-hidden="true" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
												<path d="M3 18v-6a9 9 0 0 1 18 0v6"></path>
												<path d="M21 19a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3z"></path>
												<path d="M3 19a2 2 0 0 0 2 2h1a2 2 0 0 0 2-2v-3a2 2 0 0 0-2-2H3z"></path>
											</svg>
											<span class="podcast-text">Podcast</span>
										</a>
									{/if}
								</div>
								<span class="article-meta">
									{article.titleEn} <span class="article-date">— {article.date}</span>
								</span>
							</li>
						{/each}
					</ul>

					{#if outlet.moreUrl}
						<p class="more-link">
							more writing at <a href={outlet.moreUrl} target="_blank" rel="noopener noreferrer">{outlet.nameEn}</a>
						</p>
					{/if}
				</section>
			{/each}
		</div>
	</div>
</div>

<style>
	.container {
		max-width: 1124px;
		margin: 0 auto;
		padding: 0;
	}

	.two-column {
		padding-top: 72px;
		display: flex;
		flex-wrap: wrap;
		gap: 56px 80px;
	}

	/* Left column: Intro */
	.intro {
		flex: 0 0 340px;
		min-width: 0;
	}

	.intro-small {
		margin: 0 0 10px;
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-size: 16px;
		line-height: 1.5;
		color: #111111;
		text-align: left;
	}

	.intro-large {
		margin: 0;
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-weight: 700;
		font-size: 38px;
		line-height: 1.15;
		letter-spacing: -0.02em;
		max-width: 340px;
		color: #111111;
		text-align: left;
	}

	/* Right column: Article list */
	.article-list {
		flex: 1 1 400px;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: 44px;
	}

	/* Outlet section */
	.outlet-section {
		display: flex;
		flex-direction: column;
	}

	.outlet-header {
		margin: 0 0 22px;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: 4px 14px;
		font-weight: 400;
	}

	.outlet-name-en {
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-size: 28px;
		font-weight: 600;
		line-height: 1.15;
		color: #111111;
	}

	.outlet-name-zh {
		font-family: var(--font-chinese);
		font-size: 17px;
		color: #555555;
	}

	/* Articles list */
	.articles {
		margin: 0;
		padding: 0;
		list-style: none;
		display: flex;
		flex-direction: column;
		gap: 12px;
	}

	.article-item {
		display: flex;
		flex-direction: column;
		gap: 3px;
	}

	.article-title {
		font-family: var(--font-chinese);
		font-size: 15px;
		line-height: 1.55;
		color: #111111;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
	}

	.article-title:hover {
		color: #F85C03;
	}

	.article-meta {
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-size: 12px;
		line-height: 1.5;
		color: #555555;
	}

	.article-date {
		color: #757575;
	}

	/* Article title row with podcast link */
	.article-title-row {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: 0;
	}

	.podcast-divider {
		margin: 0 8px;
		color: #D6D2CC;
		font-size: 14px;
	}

	.podcast-link {
		display: inline-flex;
		align-items: center;
		gap: 5px;
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-size: 13px;
		color: #757575;
		text-decoration: none;
		transition: color 0.15s ease;
	}

	.podcast-link:hover {
		color: #F85C03;
	}

	.podcast-link svg {
		flex-shrink: 0;
	}

	/* More link */
	.more-link {
		margin: 20px 0 0;
		font-family: 'Manrope', var(--font-heading), sans-serif;
		font-size: 14px;
		color: #111111;
	}

	.more-link a {
		color: #111111;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
	}

	.more-link a:hover {
		color: #F85C03;
	}

	/* Mobile responsive */
	@media (max-width: 768px) {
		.two-column {
			padding-top: 32px;
			flex-direction: column;
			gap: 40px;
		}

		.intro {
			flex: none;
		}

		.intro-large {
			font-size: 32px;
			max-width: none;
		}

		.article-list {
			flex: none;
		}

		.outlet-name-en {
			font-size: 28px;
			font-weight: 600;
		}

		.outlet-name-zh {
			font-size: 18px;
		}

		.article-title-row {
			flex-wrap: nowrap;
		}

		.podcast-text {
			display: none;
		}

		.podcast-link {
			gap: 0;
		}
	}
</style>
