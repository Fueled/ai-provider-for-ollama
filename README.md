# AI Provider for Ollama

![AI Provider for Ollama](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/.wordpress-org/banner-1544x500.png)

[![Support Level](https://img.shields.io/badge/support-active-green.svg)](#support-level) [![Release Version](https://img.shields.io/github/release/Fueled/ai-provider-for-ollama.svg)](https://github.com/Fueled/ai-provider-for-ollama/releases/latest) ![WordPress Plugin Required PHP Version](https://img.shields.io/wordpress/plugin/required-php/ai-provider-for-ollama) ![WordPress Plugin: Required WP Version](https://img.shields.io/wordpress/plugin/wp-version/ai-provider-for-ollama) ![WordPress Plugin: Tested WP Version](https://img.shields.io/wordpress/plugin/tested/ai-provider-for-ollama) [![GPLv2 License](https://img.shields.io/github/license/Fueled/ai-provider-for-ollama.svg)](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/LICENSE.md) [![WordPress Playground Demo](https://img.shields.io/wordpress/plugin/v/ai-provider-for-ollama?logo=wordpress&logoColor=FFFFFF&label=Live%20Demo&labelColor=3858E9&color=3858E9)](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/Fueled/ai-provider-for-ollama/trunk/.wordpress-org/blueprints/blueprint.json)

[![Test](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/test.yml/badge.svg)](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/test.yml) [![Plugin Check](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/plugin-check.yml/badge.svg)](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/plugin-check.yml) [![Dependency Review](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/dependency-review.yml/badge.svg)](https://github.com/Fueled/ai-provider-for-ollama/actions/workflows/dependency-review.yml)

> Ollama provider for the PHP and WP AI Client packages.

## Overview

Ollama provider for the [PHP AI Client SDK](https://github.com/WordPress/php-ai-client). Works as both a Composer package with the `php-ai-client` package and as a WordPress plugin with the AI Client that is bundled with WordPress 7.0+.

[Ollama](https://ollama.com/) lets you run large language models locally or remotely. Ollama exposes an [OpenAI-compatible API](https://ollama.com/blog/openai-compatibility), and this provider uses that API to communicate with any model you have pulled into Ollama (Llama, Mistral, Gemma, Phi, and many more) or any available Ollama Cloud model.

## Requirements

- PHP 8.2+
- [php-ai-client](https://github.com/WordPress/php-ai-client) `^1.3` or WordPress 7.1+
- Ollama running locally or remotely (like Ollama Cloud)

## Installation

### As a WordPress Plugin

1. Upload the plugin files to `/wp-content/plugins/ai-provider-for-ollama/`.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Go to **Settings > Ollama** to configure the host URL and see available models.

### As a Composer Package

```bash
composer require fueled/ai-provider-for-ollama
```

## Configuration

<img src="/.wordpress-org/screenshot-1.png" alt="Settings > Ollama screen showing available AI models and Host URL configuration." width="600">

### Ollama Host URL

By default, the provider connects to `http://localhost:11434`. You can change this in two ways:

1. **Environment variable** (takes precedence): Set the `OLLAMA_HOST` environment variable.
2. **WordPress admin**: Go to **Settings > Ollama** and enter your Ollama host URL.

### API Key

For local Ollama instances, no API key is needed. The plugin automatically registers an empty API key as a fallback.

For remote Ollama instances that require authentication (e.g., Ollama Cloud), enter the API key in the **Settings > Connectors** screen. If using Ollama Cloud, you also need to set your Ollama host URL in the **Settings > Ollama** screen to `https://ollama.com`.

## Usage

### With WordPress (AI Client)

```php
$result = wp_ai_client_prompt( 'Hello, how are you?' )
    ->using_provider( 'ollama' )
    ->using_system_instruction( 'You are a helpful assistant.' )
    ->generate_text();
```

### Standalone PHP (php-ai-client)

```php
use Fueled\AiProviderForOllama\Provider\OllamaProvider;
use WordPress\AiClient\AiClient;
use WordPress\AiClient\Providers\Http\DTO\ApiKeyRequestAuthentication;

require_once 'vendor/autoload.php';

$registry = AiClient::defaultRegistry();
$registry->registerProvider(OllamaProvider::class);
$registry->setProviderRequestAuthentication('ollama', new ApiKeyRequestAuthentication(''));

$result = AiClient::prompt('Hello!')
    ->usingProvider('ollama')
    ->generateText();
```

### Experimental Image Generation

Image generation is off by default. [Ollama removed its experimental image runner in 0.32.6](https://github.com/ollama/ollama/releases/tag/v0.32.6), but some models still report an image-generation capability. If you have verified that your configured Ollama server can generate images through `/api/generate`, set the `OLLAMA_ENABLE_IMAGE_GENERATION` environment variable to `1` in the PHP environment. The provider will then offer models that report image generation. Recheck compatibility if you change the configured host.

This setting does not affect the ability to send images to vision-capable text models.

### Text to Speech (Ollama 0.40.9+)

Speech models such as [`phonon`](https://ollama.com/blog/speech-models) turn text into spoken audio through Ollama's [speech endpoint](https://docs.ollama.com/capabilities/speech). Speech models currently run on Apple Silicon Macs only.

```php
$file = wp_ai_client_prompt( 'Hello from WordPress.' )
    ->using_provider( 'ollama' )
    ->as_output_speech_voice( 'Zoey' ) // Optional; the model's default voice is used otherwise.
    ->convert_text_to_speech();

$audio = base64_decode( $file->getBase64Data() );
```

Audio is returned as a 16-bit, mono, 24 kHz WAV file (`audio/wav`), the only format Ollama produces. Each request accepts up to 4,096 characters of text. The voices a model offers are listed in its `outputSpeechVoice` supported option, and in `ollama show <model>`. The language-specific `phonon` variants are licensed for non-commercial use only.

### Decisions (Ollama 0.35+)

Decision models such as `nimble` and `tev1` answer typed questions about a piece of content and return a choice, a probability, or a score with its probability distribution, instead of generated text. They run through Ollama's [System One API](https://docs.ollama.com/api/systemone) on local models only.

The AI Client has no decision capability yet, so these models are used through the provider directly rather than `wp_ai_client_prompt()`:

```php
use Fueled\AiProviderForOllama\Decisions\DecisionQuestion;
use Fueled\AiProviderForOllama\Provider\OllamaProvider;

$result = OllamaProvider::decisionModel( 'tev1' )->decide(
    array( 'comment' => $comment->comment_content ),
    array(
        'spam'  => DecisionQuestion::noul( 'Is this comment spam?' ),
        'route' => DecisionQuestion::choice(
            'How should a moderator handle it?',
            array(
                'approve' => 'Relevant and civil',
                'hold'    => 'Needs a human look',
                'trash'   => 'Abusive or off-topic',
            )
        ),
        'tone'  => DecisionQuestion::score( 'How civil is it?', array( 'Hostile', 'Neutral', 'Friendly' ) ),
    )
);

$result->getAnswer( 'spam' )->getProbability();      // 0.03
$result->getAnswer( 'route' )->getChoice();          // 'approve'
$result->getAnswer( 'route' )->isConfident( 0.9 );   // Gate automatic actions on confidence.
$result->getAnswer( 'tone' )->getScore();            // 1.7, from 0 (first level) to 2 (last level).
```

`OllamaProvider::decisionModelIds()` lists the models on your Ollama host that support decisions. A request takes up to 64 questions; choice and score questions take 2 to 26 options or levels. Invalid requests throw an `InvalidArgumentException` before anything is sent.

## Frequently Asked Questions

### Where do I report security bugs found in this plugin?

Please report security bugs found in the source code of the AI Provider for Ollama plugin through the [Patchstack Vulnerability Disclosure  Program](https://patchstack.com/database/vdp/b715f2ba-e67f-437c-9398-cb523702a7ad). The Patchstack team will assist you with verification, CVE assignment, and notify the developers of this plugin.

## Support Level

**Active:** Fueled is actively working on this, and we expect to continue work for the foreseeable future including keeping tested up to the most recent version of WordPress.  Bug reports, feature requests, questions, and pull requests are welcome.

## Changelog

A complete listing of all notable changes to AI Provider for Ollama are documented in [CHANGELOG.md](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/CHANGELOG.md).

## Contributing

Please read [CODE_OF_CONDUCT.md](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/CODE_OF_CONDUCT.md) for details on our code of conduct, [CONTRIBUTING.md](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/CONTRIBUTING.md) for details on the process for submitting pull requests to us, and [CREDITS.md](https://github.com/Fueled/ai-provider-for-ollama/blob/develop/CREDITS.md) for a listing of maintainers, contributors, and libraries for AI Provider for Ollama.

## Like what you see?

[![Work with the 10up WordPress Practice at Fueled](https://github.com/10up/.github/blob/trunk/profile/10up-github-banner.jpg)](http://10up.com/contact/)
