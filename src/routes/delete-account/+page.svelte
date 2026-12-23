<script lang="ts">
	import SiteShell from '#lib/components/site-shell.svelte';
	import Seo from '#lib/components/seo.svelte';
	import Button from '#lib/components/button.svelte';
	import Icon from '#lib/components/icon.svelte';
	import { reveal } from '#lib/actions/reveal.js';
	import { breadcrumbs, site } from '#lib/seo.js';
	import type { IconName } from '#lib/icons.js';

	const description =
		'How to delete your Aera account from the app, what gets erased, what we keep, and what to do if you can’t sign in.';

	/** Mirrors the app's own delete account screen; keep the two in step. */
	const effects: { icon: IconName; tone: string; lead: string; text: string }[] = [
		{
			icon: 'trash',
			tone: 'bg-danger-soft text-danger',
			lead: 'Erased:',
			text: 'your personal details. You’re signed out on every device, and this can’t be undone. Riding and driving share one account, so both go.'
		},
		{
			icon: 'archive',
			tone: 'bg-warn-soft text-warn',
			lead: 'Kept on record:',
			text: 'your trips, payments and receipts, ratings you gave and received, safety alerts and support requests. We keep these for legal and safety reasons, no longer linked to your details.'
		}
	];

	const steps = [
		{ title: 'Open Account', text: 'Open the Aera app and tap the Account tab at the bottom.' },
		{ title: 'Tap Privacy & security', text: 'It’s in the list on your Account page.' },
		{ title: 'Tap Delete account', text: 'You’ll see what gets erased and what we keep.' },
		{
			title: 'Ask for a code',
			text: 'Tick the box to say you understand your account can’t be recovered, then tap Send code.'
		},
		{
			title: 'Confirm it’s you',
			text: 'Enter the 6-digit code we send to your verified email, or by SMS if you don’t have one. Then tap Delete my account.'
		}
	];

	const blockers = [
		'You have a trip in progress.',
		'You have a cancellation fee to pay.',
		'A card payment is still going through.',
		'You drive with Aera, and you owe commission or are still waiting for earnings or a payout.'
	];

	/** The address the privacy policy gives for data requests. */
	const email = 'support@getaera.co';
	const mailto = `mailto:${email}?subject=${encodeURIComponent('Delete my Aera account')}&body=${encodeURIComponent('Please delete my Aera account.\n\nPhone number on the account: ')}`;
</script>

<Seo
	title="Delete your Aera account"
	{description}
	path="/delete-account"
	jsonLd={[
		{
			'@type': 'WebPage',
			'@id': `${site.origin}/delete-account#webpage`,
			url: `${site.origin}/delete-account`,
			name: 'Delete your Aera account',
			description,
			isPartOf: { '@id': `${site.origin}/#website` },
			about: { '@id': `${site.origin}/#organization` },
			inLanguage: 'en-NG'
		},
		breadcrumbs([
			{ name: 'Home', path: '/' },
			{ name: 'Delete your account', path: '/delete-account' }
		])
	]}
/>

<SiteShell current="legal">
	<div class="shell w-full pt-16 pb-30 max-wide:pt-10 max-wide:pb-20">
		<div class="mx-auto flex max-w-190 flex-col">
			<a
				href="/"
				class="flex items-center gap-2 self-start text-sm font-medium text-muted no-underline transition-colors hover:text-ink"
			>
				<Icon name="arrow-left" size={16} />
				Back to home
			</a>

			<h1
				use:reveal
				class="mt-8 reveal text-[56px]/[62px] font-semibold tracking-[-0.04em] max-wide:text-[40px]/[46px]"
			>
				Delete your account
			</h1>
			<p use:reveal={{ delay: 80 }} class="mt-4 max-w-[600px] reveal text-lg/[30px] text-muted">
				You can delete your Aera account yourself, in the app, at any time. Here’s how, and what
				happens to your data.
			</p>

			<div
				class="mt-10 flex flex-col gap-12 rounded-3xl border border-line p-10 max-wide:gap-10 max-wide:p-5"
			>
				<section aria-labelledby="how">
					<h2 id="how" class="text-[22px]/[30px] font-semibold tracking-[-0.01em]">
						How to delete your account
					</h2>

					<div class="mt-5 rounded-2xl bg-surface p-7 max-wide:p-5">
						<h3 class="text-sm font-semibold text-accent">In the app</h3>
						<ol class="m-0 mt-5 flex list-none flex-col gap-6 p-0">
							{#each steps as step, i (step.title)}
								<li class="flex items-start gap-4">
									<span
										class="flex size-8 shrink-0 items-center justify-center rounded-full bg-ink text-sm font-semibold text-paper"
										aria-hidden="true"
									>
										{i + 1}
									</span>
									<span class="flex flex-col gap-0.5 pt-1">
										<span class="text-base/6 font-semibold">{step.title}</span>
										<span class="text-[15px]/6 text-muted">{step.text}</span>
									</span>
								</li>
							{/each}
						</ol>
						<p class="mt-6 border-t border-line pt-5 text-[15px]/6 text-muted">
							Never share the code. Aera staff will never ask you for it.
						</p>
					</div>

					<div class="mt-4 rounded-2xl bg-surface p-7 max-wide:p-5">
						<h3 class="text-sm font-semibold text-accent">Can’t get into the app?</h3>
						<p class="mt-3 text-[15px]/6 text-muted">
							Email us and ask us to delete your account. Include the phone number you signed up
							with, so we can find it and check it’s you.
						</p>
						<Button href={mailto} size="lg" class="mt-5 max-wide:w-full">
							<Icon name="envelope-simple" size={20} />
							Email {email}
						</Button>
					</div>
				</section>

				<section aria-labelledby="what-happens">
					<h2 id="what-happens" class="text-[22px]/[30px] font-semibold tracking-[-0.01em]">
						What happens when you delete it
					</h2>
					<ul class="m-0 mt-5 flex list-none flex-col gap-5 p-0">
						{#each effects as effect (effect.lead)}
							<li class="flex items-start gap-4">
								<span
									class={[
										'flex size-10 shrink-0 items-center justify-center rounded-xl',
										effect.tone
									]}
								>
									<Icon name={effect.icon} size={20} />
								</span>
								<span class="text-base/[26px] text-muted">
									<b class="font-semibold text-ink">{effect.lead}</b>
									{effect.text}
								</span>
							</li>
						{/each}
					</ul>
					<p class="mt-5 text-base/[26px] text-muted">
						Want a copy of your data first? In the app, go to Account → Privacy & security →
						Download your data. Our <a href="/privacy" class="text-accent underline">
							privacy policy
						</a> covers how we handle your data.
					</p>
				</section>

				<section aria-labelledby="not-yet">
					<h2 id="not-yet" class="text-[22px]/[30px] font-semibold tracking-[-0.01em]">
						If the app says you can’t delete it yet
					</h2>
					<p class="mt-3 text-base/[26px] text-muted">
						Something is still open on your account. Once it’s settled, you can try again. It’ll be
						one of these:
					</p>
					<ul class="m-0 mt-4 flex list-disc flex-col gap-2 pl-5 text-base/[26px] text-muted">
						{#each blockers as blocker (blocker)}
							<li>{blocker}</li>
						{/each}
					</ul>
				</section>
			</div>
		</div>
	</div>
</SiteShell>
