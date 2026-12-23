
![alt XOOPS CMS](https://xoops.org/images/logoXoops4GithubRepository.png)

# XOOPS Core 2.6 (archived)

> **XOOPS 2.6.0 was an experiment and is no longer developed.**
>
> It never had a stable release and gets no updates or security fixes. Please do not use it for a website.
>
> XOOPS is developed in [XOOPS/xoops](https://github.com/XOOPS/xoops):
>
> - Download the current version: [releases](https://github.com/XOOPS/xoops/releases/latest)
> - Report a problem: [issues](https://github.com/XOOPS/xoops/issues)
> - Report a security problem: [security policy](https://github.com/XOOPS/xoops/blob/2.7.x/SECURITY.md)
>
> This repository is read-only and stays online for its history.

[![Backers on Open Collective](https://opencollective.com/XoopsCore/backers/badge.svg)](#backers) [![Sponsors on Open Collective](https://opencollective.com/XoopsCore/sponsors/badge.svg)](#sponsors) [![CI](https://github.com/XOOPS/XoopsCore26/actions/workflows/ci.yml/badge.svg)](https://github.com/XOOPS/XoopsCore26/actions/workflows/ci.yml)
[![Software License](https://img.shields.io/badge/license-GPL-brightgreen.svg?style=flat)](docs/license.txt)
[![Coverage Status](https://img.shields.io/scrutinizer/coverage/g/XOOPS/XoopsCore.svg?style=flat)](https://scrutinizer-ci.com/g/XOOPS/XoopsCore/code-structure)
[![Quality Score](https://img.shields.io/scrutinizer/g/XOOPS/XoopsCore.svg?style=flat)](https://scrutinizer-ci.com/g/XOOPS/XoopsCore)
[![Last alpha of XOOPS 2.6](https://img.shields.io/github/v/release/XOOPS/XoopsCore26?include_prereleases&style=flat&label=last%20alpha%20of%202.6&color=lightgrey)](https://github.com/XOOPS/XoopsCore26/releases)

## Developer Installation

These steps are kept for reference. They describe how to set up XOOPS 2.6:

You will need a development environment with at least PHP 8.4 and MySQL 5.6 or equivalent MariaDB.

You will need to interact with [GitHub.com](https://guides.github.com/)

You will need to have Composer installed. You can get it here: https://getcomposer.org/

Fork the [XoopsCore](https://github.com/XOOPS/XoopsCore) repository to your account on GitHub.

Clone your fork to your development environment.

Composer is used to manage the libraries that XOOPS depends on. Composer uses
the `composer.json` file for instructions about what is needed. To get started
with a fresh fork, run this commands from the main directory (usually XoopsCore)
of your cloned fork. (For *nix systems, use 'cp' instead of 'copy'.)

```
copy composer.json.dist composer.json
composer install
```

When you update your fork with the latest changes you should run this command:

```
composer update
```

Configure your web server to point to the `htdocs` directory as the webroot
(i.e. add a virtual host in Apache.)

Open the webroot in your browser to complete the XOOPS install.

Pull requests for the current XOOPS versions are welcome in [XOOPS/xoops](https://github.com/XOOPS/xoops).

You can see the full Installation in under 4:40 min in this video:

[![XOOPS CMS](http://img.youtube.com/vi/xM8xzbGcdgA/0.jpg)](http://www.youtube.com/watch?v=xM8xzbGcdgA)

## Awesome contributors:

<a href="https://github.com/XOOPS/XoopsCore/graphs/contributors"><img src="https://opencollective.com/XoopsCore/contributors.svg?width=890" /></a>

## Contributing

Thank you for considering contributing to the XOOPS Project. See [CONTRIBUTING](https://github.com/XOOPS/xoops/blob/2.7.x/CONTRIBUTING.md) file.

[![Work in Progress](https://badge.waffle.io/xoops/xoopscore.svg?label=Work%20In%20Progress&title=Work%20In%20Progress)](http://waffle.io/xoops/xoopscore)


## Backers

Support us with a monthly donation and help us continue our activities. [[Become a backer](https://opencollective.com/XoopsCore#backer)]

<a href="https://opencollective.com/XoopsCore/backer/0/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/0/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/1/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/1/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/2/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/2/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/3/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/3/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/4/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/4/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/5/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/5/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/6/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/6/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/7/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/7/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/8/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/8/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/9/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/9/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/10/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/10/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/11/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/11/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/12/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/12/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/13/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/13/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/14/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/14/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/15/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/15/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/16/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/16/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/17/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/17/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/18/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/18/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/19/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/19/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/20/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/20/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/21/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/21/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/22/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/22/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/23/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/23/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/24/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/24/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/25/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/25/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/26/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/26/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/27/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/27/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/28/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/28/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/backer/29/website" target="_blank"><img src="https://opencollective.com/XoopsCore/backer/29/avatar.svg"></a>


## Sponsors

Become a sponsor and get your logo on our README on Github with a link to your site. [[Become a sponsor](https://opencollective.com/XoopsCore#sponsor)]

<a href="https://opencollective.com/XoopsCore/sponsor/0/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/0/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/1/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/1/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/2/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/2/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/3/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/3/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/4/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/4/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/5/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/5/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/6/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/6/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/7/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/7/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/8/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/8/avatar.svg"></a>
<a href="https://opencollective.com/XoopsCore/sponsor/9/website" target="_blank"><img src="https://opencollective.com/XoopsCore/sponsor/9/avatar.svg"></a>

A huge thank you to [JetBrains](https://www.jetbrains.com/) for supporting the development of this project with complimentary [PhpStorm](https://www.jetbrains.com/phpstorm/) licenses.
