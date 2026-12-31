# Chinese (Simplified) language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/chinese-simplified?color=success&label=stable)](https://packagist.org/packages/flarum-lang/chinese-simplified)
[![License](https://img.shields.io/packagist/l/flarum-lang/chinese-simplified)](https://packagist.org/packages/flarum-lang/chinese-simplified)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/chinese-simplified)](https://packagist.org/packages/flarum-lang/chinese-simplified/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/chinese-simplified)](https://packagist.org/packages/flarum-lang/chinese-simplified/stats)

Chinese (Simplified) translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> or newer.

[阅读简体中文版](https://github.com/flarum-lang/chinese-simplified/blob/2.x/README-zh_Hans.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 2.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 1.x? [Go to the language pack for Flarum 1.x](https://github.com/flarum-lang/chinese-simplified/tree/master).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Chinese (Simplified) on Weblate](https://weblate.rob006.net/languages/zh_Hans/flarum2/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` branch, `translations/zh_Hans/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@thatsgolden](https://github.com/thatsgolden). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/chinese-simplified:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/chinese-simplified` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/chinese-simplified
php flarum cache:clear
```

Extension Manager clears the cache by itself.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/chinese-simplified:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/chinese-simplified/issues) or on the [forum](https://discuss.flarum.org/d/22690).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/zh_Hans/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/zh_Hans/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/zh_Hans/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/zh_Hans/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/zh_Hans/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/zh_Hans/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/zh_Hans/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/zh_Hans/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/zh_Hans/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/zh_Hans/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/zh_Hans/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/zh_Hans/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/zh_Hans/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/zh_Hans/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/zh_Hans/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/zh_Hans/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/zh_Hans/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/zh_Hans/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/zh_Hans/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/zh_Hans/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/zh_Hans/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/zh_Hans/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/zh_Hans/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/zh_Hans/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/zh_Hans/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/zh_Hans/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-author-change/zh_Hans/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/zh_Hans/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/zh_Hans/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/zh_Hans/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/zh_Hans/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/zh_Hans/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/zh_Hans/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/zh_Hans/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/zh_Hans/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/zh_Hans/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/zh_Hans/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/zh_Hans/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/zh_Hans/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/zh_Hans/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/zh_Hans/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/zh_Hans/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/zh_Hans/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/zh_Hans/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/zh_Hans/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/zh_Hans/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/zh_Hans/) |
| [`fof/first-post-approval`](https://github.com/FriendsOfFlarum/first-post-approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-first-post-approval/zh_Hans/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/zh_Hans/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/zh_Hans/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/zh_Hans/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/zh_Hans/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-widgets-core/zh_Hans/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/zh_Hans/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/zh_Hans/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/zh_Hans/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/zh_Hans/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/zh_Hans/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/zh_Hans/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/zh_Hans/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/zh_Hans/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/zh_Hans/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/zh_Hans/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/zh_Hans/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/zh_Hans/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/zh_Hans/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/zh_Hans/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/zh_Hans/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/zh_Hans/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/zh_Hans/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/zh_Hans/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/zh_Hans/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/zh_Hans/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/zh_Hans/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/zh_Hans/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/zh_Hans/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/zh_Hans/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/zh_Hans/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/zh_Hans/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/zh_Hans/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/zh_Hans/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/zh_Hans/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/zh_Hans/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/zh_Hans/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/zh_Hans/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/zh_Hans/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/zh_Hans/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/zh_Hans/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/zh_Hans/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/zh_Hans/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/zh_Hans/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/zh_Hans/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/zh_Hans/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/zh_Hans/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/zh_Hans/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-top-posters-widget/zh_Hans/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/zh_Hans/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/zh_Hans/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/zh_Hans/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/zh_Hans/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/zh_Hans/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/zh_Hans/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/zh_Hans/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/zh_Hans/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/zh_Hans/) |
| [`anto0102/mailguard`](https://github.com/anto0102/MailGuard) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/anto0102-mailguard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/anto0102-mailguard/zh_Hans/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/zh_Hans/) |
| [`asyntai/flarum-chatbot`](https://github.com/asyntai/flarum-chatbot) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/asyntai-chatbot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/asyntai-chatbot/zh_Hans/) |
| [`captchala/flarum`](https://github.com/Captcha-La/captchala-flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/captchala-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/captchala-flarum/zh_Hans/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/zh_Hans/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/zh_Hans/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/zh_Hans/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/zh_Hans/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/zh_Hans/) |
| [`dashzeveg/flarum-ads-manager`](https://github.com/dashzeveg/flarum-ads-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/dashzeveg-ads-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-ads-manager/zh_Hans/) |
| [`dashzeveg/flarum-custom-head`](https://github.com/dashzeveg/flarum-custom-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/dashzeveg-custom-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-custom-head/zh_Hans/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/zh_Hans/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/zh_Hans/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/zh_Hans/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/zh_Hans/) |
| [`datlechin/flarum-debugbar`](https://github.com/datlechin/flarum-debugbar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-debugbar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-debugbar/zh_Hans/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/zh_Hans/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/zh_Hans/) |
| [`datlechin/flarum-link-clicks`](https://github.com/datlechin/flarum-link-clicks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-link-clicks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-clicks/zh_Hans/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/zh_Hans/) |
| [`datlechin/flarum-mermaid`](https://github.com/datlechin/flarum-mermaid) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-mermaid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-mermaid/zh_Hans/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/zh_Hans/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/zh_Hans/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/zh_Hans/) |
| [`datlechin/flarum-passkey`](https://github.com/datlechin/flarum-passkey) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-passkey/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-passkey/zh_Hans/) |
| [`datlechin/flarum-placements`](https://github.com/datlechin/flarum-placements) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-placements/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-placements/zh_Hans/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/zh_Hans/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/zh_Hans/) |
| [`datlechin/flarum-references`](https://github.com/datlechin/flarum-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-references/zh_Hans/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/zh_Hans/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/zh_Hans/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/zh_Hans/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/zh_Hans/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/zh_Hans/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/zh_Hans/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/zh_Hans/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-inline-audio/zh_Hans/) |
| [`ekumanov/flarum-ext-markdown-tables`](https://github.com/ekumanov/flarum-ext-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ekumanov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-markdown-tables/zh_Hans/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-new-posts-notice/zh_Hans/) |
| [`ekumanov/flarum-ext-post-search`](https://github.com/ekumanov/flarum-ext-post-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ekumanov-post-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-post-search/zh_Hans/) |
| [`ernestdefoe/aurora`](https://github.com/ernestdefoe/aurora) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-aurora/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-aurora/zh_Hans/) |
| [`ernestdefoe/calendar`](https://github.com/ernestdefoe/calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-calendar/zh_Hans/) |
| [`ernestdefoe/cascade`](https://github.com/ernestdefoe/cascade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-cascade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cascade/zh_Hans/) |
| [`ernestdefoe/connect`](https://github.com/ernestdefoe/connect) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-connect/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-connect/zh_Hans/) |
| [`ernestdefoe/cross-references`](https://github.com/ernestdefoe/cross-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cross-references/zh_Hans/) |
| [`ernestdefoe/digest-mail`](https://github.com/ernestdefoe/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-digest-mail/zh_Hans/) |
| [`ernestdefoe/discussion-participants`](https://github.com/ernestdefoe/discussion-participants) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-discussion-participants/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-discussion-participants/zh_Hans/) |
| [`ernestdefoe/federation`](https://github.com/ernestdefoe/federation) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-federation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-federation/zh_Hans/) |
| [`ernestdefoe/flarum-facebook-post`](https://github.com/ernestdefoe/flarum-facebook-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-facebook-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-facebook-post/zh_Hans/) |
| [`ernestdefoe/garrison`](https://github.com/ernestdefoe/garrison) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-garrison/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-garrison/zh_Hans/) |
| [`ernestdefoe/giveaways`](https://github.com/ernestdefoe/giveaways) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-giveaways/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-giveaways/zh_Hans/) |
| [`ernestdefoe/google-fonts`](https://github.com/ernestdefoe/google-fonts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-google-fonts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-google-fonts/zh_Hans/) |
| [`ernestdefoe/group-messages`](https://github.com/ernestdefoe/group-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-group-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-group-messages/zh_Hans/) |
| [`ernestdefoe/hashtags`](https://github.com/ernestdefoe/hashtags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-hashtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-hashtags/zh_Hans/) |
| [`ernestdefoe/hero-builder`](https://github.com/ernestdefoe/hero-builder) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-hero-builder/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-hero-builder/zh_Hans/) |
| [`ernestdefoe/importer`](https://github.com/ernestdefoe/importer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-importer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-importer/zh_Hans/) |
| [`ernestdefoe/janitor`](https://github.com/ernestdefoe/janitor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-janitor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-janitor/zh_Hans/) |
| [`ernestdefoe/logo-manager`](https://github.com/ernestdefoe/logo-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-logo-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-logo-manager/zh_Hans/) |
| [`ernestdefoe/maintenance`](https://github.com/ernestdefoe/maintenance) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-maintenance/zh_Hans/) |
| [`ernestdefoe/marginalia`](https://github.com/ernestdefoe/marginalia) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-marginalia/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-marginalia/zh_Hans/) |
| [`ernestdefoe/mobile-tab`](https://github.com/ernestdefoe/mobiletab) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-mobile-tab/zh_Hans/) |
| [`ernestdefoe/onair`](https://github.com/ernestdefoe/onair) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-onair/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-onair/zh_Hans/) |
| [`ernestdefoe/opensearch`](https://github.com/ernestdefoe/opensearch) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-opensearch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-opensearch/zh_Hans/) |
| [`ernestdefoe/respawn`](https://github.com/ernestdefoe/respawn) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-respawn/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-respawn/zh_Hans/) |
| [`ernestdefoe/ridge`](https://github.com/ernestdefoe/ridge) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-ridge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-ridge/zh_Hans/) |
| [`ernestdefoe/roleplay`](https://github.com/ernestdefoe/roleplay) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-roleplay/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-roleplay/zh_Hans/) |
| [`ernestdefoe/scribe`](https://github.com/ernestdefoe/scribe) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-scribe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-scribe/zh_Hans/) |
| [`ernestdefoe/since`](https://github.com/ernestdefoe/since) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-since/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-since/zh_Hans/) |
| [`ernestdefoe/social-groups`](https://github.com/ernestdefoe/social-groups) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-social-groups/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-social-groups/zh_Hans/) |
| [`ernestdefoe/steward`](https://github.com/ernestdefoe/steward) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-steward/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-steward/zh_Hans/) |
| [`ernestdefoe/theme-toggle`](https://github.com/ernestdefoe/theme-toggle) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-theme-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-theme-toggle/zh_Hans/) |
| [`ernestdefoe/topic-map`](https://github.com/ernestdefoe/topic-map) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-topic-map/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-topic-map/zh_Hans/) |
| [`ernestdefoe/tributary`](https://github.com/ernestdefoe/tributary) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-tributary/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-tributary/zh_Hans/) |
| [`ernestdefoe/typesense`](https://github.com/ernestdefoe/typesense) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-typesense/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-typesense/zh_Hans/) |
| [`ernestdefoe/verbatim`](https://github.com/ernestdefoe/verbatim) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-verbatim/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-verbatim/zh_Hans/) |
| [`ernestdefoe/wardrobe`](https://github.com/ernestdefoe/wardrobe) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-wardrobe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-wardrobe/zh_Hans/) |
| [`ernestdefoe/warren`](https://github.com/ernestdefoe/warren) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ernestdefoe-warren/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-warren/zh_Hans/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/zh_Hans/) |
| [`forumaker/bento`](https://github.com/forumaker/Bento) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-bento/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-bento/zh_Hans/) |
| [`forumaker/friendship`](https://github.com/forumaker/Friendship) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-friendship/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-friendship/zh_Hans/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/zh_Hans/) |
| [`forumaker/magicdice`](https://github.com/forumaker/magicdice) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-magicdice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicdice/zh_Hans/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/zh_Hans/) |
| [`forumaker/magicslider`](https://github.com/forumaker/magicslider) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-magicslider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicslider/zh_Hans/) |
| [`forumaker/profile-cover`](https://github.com/forumaker/Profile-Cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-profile-cover/zh_Hans/) |
| [`forumaker/statser`](https://github.com/forumaker/Statser) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-statser/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-statser/zh_Hans/) |
| [`forumaker/steam-oauth`](https://github.com/forumaker/Steam-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-steam-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-steam-oauth/zh_Hans/) |
| [`forumaker/vk-oauth`](https://github.com/forumaker/VK-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-vk-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-vk-oauth/zh_Hans/) |
| [`forumaker/yandex-oauth`](https://github.com/forumaker/Yandex-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-yandex-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-yandex-oauth/zh_Hans/) |
| [`forumaker/yandex-smartcaptcha`](https://github.com/forumaker/Yandex-SmartCaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumaker-yandex-smartcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-yandex-smartcaptcha/zh_Hans/) |
| [`forumfortress/flarum`](https://github.com/Forum-Fortress/flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/forumfortress-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumfortress-flarum/zh_Hans/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/zh_Hans/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/zh_Hans/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-relative-url/zh_Hans/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/zh_Hans/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-bump/zh_Hans/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-custom-profile-page/zh_Hans/) |
| [`huseyinfiliz/discussion-ban`](https://github.com/huseyinfiliz/discussion-ban) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-discussion-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-discussion-ban/zh_Hans/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/zh_Hans/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-guest/zh_Hans/) |
| [`huseyinfiliz/language-detection`](https://github.com/huseyinfiliz/language-detection) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-language-detection/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-language-detection/zh_Hans/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/zh_Hans/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/zh_Hans/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/zh_Hans/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/zh_Hans/) |
| [`huseyinfiliz/rewind`](https://github.com/huseyinfiliz/rewind) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-rewind/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-rewind/zh_Hans/) |
| [`huseyinfiliz/simple-dark-mode`](https://github.com/huseyinfiliz/simple-dark-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-simple-dark-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-simple-dark-mode/zh_Hans/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/zh_Hans/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/zh_Hans/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/zh_Hans/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/zh_Hans/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/zh_Hans/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/zh_Hans/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/zh_Hans/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/zh_Hans/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/zh_Hans/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/zh_Hans/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/zh_Hans/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/zh_Hans/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/zh_Hans/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/zh_Hans/) |
| [`irmmr/flarum-ext-rtl`](https://github.com/irmmr/flarum-ext-rtl) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/irmmr-rtl/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/irmmr-rtl/zh_Hans/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/zh_Hans/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/zh_Hans/) |
| [`kbexit/auto-lock`](https://linkrobins.com/KBExit/flarum-auto-lock.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-auto-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-lock/zh_Hans/) |
| [`kbexit/auto-verify`](https://linkrobins.com/KBExit/flarum-auto-verify.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-auto-verify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-verify/zh_Hans/) |
| [`kbexit/badge-labels`](https://linkrobins.com/KBExit/flarum-badge-labels.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-badge-labels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-badge-labels/zh_Hans/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-birdseye/zh_Hans/) |
| [`kbexit/clipboard`](https://linkrobins.com/KBExit/flarum-clipboard.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-clipboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-clipboard/zh_Hans/) |
| [`kbexit/countdown-widget`](https://linkrobins.com/KBExit/flarum-countdown-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-countdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-countdown-widget/zh_Hans/) |
| [`kbexit/discussion-banners`](https://linkrobins.com/KBExit/flarum-discussion-banners.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-discussion-banners/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-discussion-banners/zh_Hans/) |
| [`kbexit/font-sizer`](https://linkrobins.com/KBExit/flarum-font-sizer.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-font-sizer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-font-sizer/zh_Hans/) |
| [`kbexit/html-widget`](https://linkrobins.com/KBExit/flarum-html-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-html-widget/zh_Hans/) |
| [`kbexit/link-gate`](https://linkrobins.com/KBExit/flarum-link-gate.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-link-gate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-link-gate/zh_Hans/) |
| [`kbexit/markdown-widget`](https://linkrobins.com/KBExit/flarum-markdown-widget.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-markdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-markdown-widget/zh_Hans/) |
| [`kbexit/mobile-logo`](https://linkrobins.com/KBExit/flarum-mobile-logo.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-mobile-logo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-mobile-logo/zh_Hans/) |
| [`kbexit/op`](https://linkrobins.com/KBExit/flarum-op.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-op/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-op/zh_Hans/) |
| [`kbexit/referral`](https://linkrobins.com/KBExit/flarum-referral.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-referral/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-referral/zh_Hans/) |
| [`kbexit/shoutbox`](https://linkrobins.com/KBExit/flarum-shoutbox.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-shoutbox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-shoutbox/zh_Hans/) |
| [`kbexit/support`](https://linkrobins.com/KBExit/flarum-support.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-support/zh_Hans/) |
| [`kbexit/toc`](https://linkrobins.com/KBExit/flarum-toc.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-toc/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-toc/zh_Hans/) |
| [`kbexit/warble`](https://linkrobins.com/KBExit/flarum-warble.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-warble/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-warble/zh_Hans/) |
| [`kbexit/wiki`](https://linkrobins.com/KBExit/flarum-wiki.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/kbexit-wiki/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-wiki/zh_Hans/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/zh_Hans/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/zh_Hans/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/zh_Hans/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/zh_Hans/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/zh_Hans/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/zh_Hans/) |
| [`peopleinside/fla-powcaptcha`](https://github.com/PeopleInside/fla-powcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/peopleinside-fla-powcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/peopleinside-fla-powcaptcha/zh_Hans/) |
| [`peopleinside/flarum-ext-antiflood`](https://github.com/PeopleInside/flarum-ext-antiflood) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/peopleinside-antiflood/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/peopleinside-antiflood/zh_Hans/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/pianotell-flamoji/zh_Hans/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-llms-txt/zh_Hans/) |
| [`ralkage/flarum-ext-account-lockout`](https://github.com/Ralkage/flarum-ext-account-lockout) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-account-lockout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-account-lockout/zh_Hans/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-ad-management/zh_Hans/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-cap-captcha/zh_Hans/) |
| [`ralkage/flarum-ext-civility-filter`](https://github.com/Ralkage/flarum-ext-civility-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-civility-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-civility-filter/zh_Hans/) |
| [`ralkage/flarum-ext-linked-accounts`](https://github.com/Ralkage/flarum-ext-linked-accounts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-linked-accounts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-linked-accounts/zh_Hans/) |
| [`ralkage/flarum-ext-profile-messages`](https://github.com/Ralkage/flarum-ext-profile-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-profile-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-profile-messages/zh_Hans/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-censor/zh_Hans/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-counter/zh_Hans/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/zh_Hans/) |
| [`ramon/auth-modals`](https://github.com/ram0ng1/auth-modals) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-auth-modals/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-auth-modals/zh_Hans/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/zh_Hans/) |
| [`ramon/backup`](https://github.com/ram0ng1/backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-backup/zh_Hans/) |
| [`ramon/canela`](https://github.com/ram0ng1/canela) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-canela/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-canela/zh_Hans/) |
| [`ramon/chat`](https://github.com/ram0ng1/chat) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-chat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-chat/zh_Hans/) |
| [`ramon/classifieds`](https://github.com/ram0ng1/classifieds) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-classifieds/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-classifieds/zh_Hans/) |
| [`ramon/guest-cta`](https://github.com/ram0ng1/guest-cta) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-guest-cta/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-guest-cta/zh_Hans/) |
| [`ramon/mail-reply`](https://github.com/ram0ng1/mail-reply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-mail-reply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-mail-reply/zh_Hans/) |
| [`ramon/point-system`](https://github.com/ram0ng1/point-system) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-point-system/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-point-system/zh_Hans/) |
| [`ramon/stickers`](https://github.com/ram0ng1/stickers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-stickers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-stickers/zh_Hans/) |
| [`ramon/verified`](https://github.com/ram0ng1/verified) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/ramon-verified/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-verified/zh_Hans/) |
| [`resofire/blog-cards`](https://github.com/ResofireV2/blog-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/resofire-blog-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-blog-cards/zh_Hans/) |
| [`resofire/digest-mail`](https://github.com/ResofireV2/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/resofire-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-digest-mail/zh_Hans/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-menu-control/zh_Hans/) |
| [`resofire/mobile-search`](https://github.com/ResofireV2/mobile-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/resofire-mobile-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-mobile-search/zh_Hans/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/zh_Hans/) |
| [`stezkoy/flarum-ai-openreply`](https://github.com/Stezkoy/flarum-ai-openreply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-ai-openreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-ai-openreply/zh_Hans/) |
| [`stezkoy/flarum-audex`](https://github.com/Stezkoy/flarum-audex) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-audex/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-audex/zh_Hans/) |
| [`stezkoy/flarum-doorquest`](https://github.com/Stezkoy/flarum-doorquest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-doorquest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-doorquest/zh_Hans/) |
| [`stezkoy/flarum-feed2forum`](https://github.com/Stezkoy/flarum-feed2forum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-feed2forum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-feed2forum/zh_Hans/) |
| [`stezkoy/flarum-modularis`](https://github.com/Stezkoy/flarum-modularis) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-modularis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-modularis/zh_Hans/) |
| [`stezkoy/flarum-pagify`](https://github.com/Stezkoy/flarum-pagify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-pagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-pagify/zh_Hans/) |
| [`stezkoy/flarum-telegram-notify`](https://github.com/Stezkoy/flarum-telegram-notify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-telegram-notify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-telegram-notify/zh_Hans/) |
| [`stezkoy/flarum-time-of-magic`](https://github.com/Stezkoy/flarum-time-of-magic) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/stezkoy-time-of-magic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-time-of-magic/zh_Hans/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/zh_Hans/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/zh_Hans/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/zh_Hans/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/zh_Hans/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/zh_Hans/) |
| [`tapao/auto-ai-moderation`](https://github.com/Tapao-NonSen/Auto-AI-Moderation) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tapao-auto-ai-moderation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-auto-ai-moderation/zh_Hans/) |
| [`tapao/custom-landing-page`](https://github.com/Tapao-NonSen/Custom-Landing-Page) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tapao-custom-landing-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-custom-landing-page/zh_Hans/) |
| [`tapao/line-notification`](https://github.com/Tapao-NonSen/LINE-Notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tapao-line-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-line-notification/zh_Hans/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/zh_Hans/) |
| [`tryhackx/flarum-advanced-pages`](https://github.com/TryHackX/flarum-advanced-pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-advanced-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-advanced-pages/zh_Hans/) |
| [`tryhackx/flarum-cover-studio`](https://github.com/TryHackX/flarum-cover-studio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-cover-studio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-cover-studio/zh_Hans/) |
| [`tryhackx/flarum-homepage-blocks`](https://github.com/TryHackX/flarum-homepage-blocks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-homepage-blocks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-homepage-blocks/zh_Hans/) |
| [`tryhackx/flarum-magnet-link`](https://github.com/TryHackX/flarum-magnet-link) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-magnet-link/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-magnet-link/zh_Hans/) |
| [`tryhackx/flarum-thumb-sliders`](https://github.com/TryHackX/flarum-thumb-sliders) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-thumb-sliders/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-thumb-sliders/zh_Hans/) |
| [`tryhackx/flarum-topic-rating`](https://github.com/TryHackX/flarum-topic-rating) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/tryhackx-topic-rating/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-topic-rating/zh_Hans/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/zh_Hans/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/zh_Hans/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/zh_Hans/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/zh_Hans/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/zh_Hans/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hans/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/zh_Hans/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/zh-cn.js).
