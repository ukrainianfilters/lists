<p align="right">
  <b>English</b> | <a href="CONTRIBUTING.md">Українська</a>
</p>

# Contributing

## List Organization Standards

1. Each rule must be added to the appropriate thematic block of a specific filter list (e.g., Advertising Networks, Scripts, General Rules, etc.).

2. Rules must be sorted in ascending order within the respective thematic block to which they are added.

3. If changes are made to existing rules that contain a list of domains separated by `,` or `|` characters, such a list of domains must be sorted in ascending order after adding the new domain(s).

## Exception Rules

Our team pays special attention to creating filtering rules to ensure a high-quality and safe experience for users. In the process of developing these rules, we consider the importance of social responsibility and support for charitable initiatives.

In order to support charitable organizations and verified fundraisers for the needs of the Defense Forces of Ukraine, we [create exceptions](https://mastodon.online/@serhiyguryev/112954189339094220) for banners that advertise these initiatives. This allows us not only to preserve important information for users, but also to promote fundraising for charitable causes. We believe that such exceptions will help raise awareness of important social projects and provide support to those who need it.

## Sandbox

If you have created filtering rules and want them added to the respective filter lists, but you do not want to spend time sorting them or do not know which thematic block to add your rules to, you can use the sandbox:

1. Create a [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks) of the [sandbox](https://github.com/ukrainianfilters/sandbox) repository and add the rules to the files (lists) with the corresponding filters: `ads.txt`, `annoyances.txt`, or `privacy.txt`, located in separate directories
2. Create a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) (after passing testing, your rules will be added directly by the project maintainers with attribution)
