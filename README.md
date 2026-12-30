# JobBot — Laravel AI Chatbot Package

[![Latest Version on Packagist](https://img.shields.io/packagist/v/ddt/jobbot.svg?style=flat-square)](https://packagist.org/packages/ddt/jobbot)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

A plug-and-play AI chatbot for Laravel recruitment platforms. Recruiters can search candidates and jobs, parse resumes and add candidates from a single chat widget, with an AI fallback for everything else.

📖 **Case study:** [vishwjeet.in/projects/jobbot](https://www.vishwjeet.in/projects/jobbot)

---

## Features

- **Candidate search** — find candidates by skill, straight from your database
- **Job search** — find jobs by skill or title
- **Resume parser** — upload a PDF, DOC or DOCX and extract name, email, phone and skills with AI
- **Add candidate** — a step-by-step, multi-turn form inside the chat
- **My profile** — show the logged-in user's details
- **AI fallback** — answers any other question through the OpenRouter API
- **Voice input** — record a question with the microphone (see [Voice input](#voice-input))
- **Customisable** — intents JSON, custom handlers, config and views are all publishable

---

## Requirements

| Requirement | Version |
|---|---|
| PHP | ^8.1 |
| Laravel | 10, 11 or 12 |
| `pdftotext` (poppler-utils) | For PDF resumes |
| `antiword` | For DOC resumes |
| [spatie/laravel-permission](https://github.com/spatie/laravel-permission) | New candidates get the `Candidate` role |

---

## Installation

### 1. Install with Composer

```bash
composer require ddt/jobbot
```

### 2. Run the installer

```bash
php artisan jobbot:install
```

The installer:

- publishes `config/jobbot.php`
- publishes the views to `resources/views/vendor/jobbot/`
- creates `jobbot/intents.json` in your project root
- adds any missing keys to `.env`

### 3. Set your OpenRouter API key

```env
OPENROUTER_KEY=your_openrouter_api_key_here
JOBBOT_AI_MODEL=nex-agi/nex-n2-pro:free
JOBBOT_NAME="Job Sphere Assistant"
JOBBOT_INITIALS=JS
```

Get a key at [openrouter.ai/keys](https://openrouter.ai/keys).

### 4. Add the widget to your layout

```blade
{{-- resources/views/layouts/app.blade.php --}}
<!DOCTYPE html>
<html>
<head>
    <meta name="csrf-token" content="{{ csrf_token() }}">
</head>
<body>
    {{-- your content --}}

    @include('jobbot::components.job-bot')
</body>
</html>
```

The chatbot appears in the bottom-right corner.

---

## Configuration

`config/jobbot.php`:

```php
return [
    'openrouter_key'   => env('OPENROUTER_KEY', ''),
    'openrouter_model' => env('JOBBOT_AI_MODEL', 'nex-agi/nex-n2-pro:free'),

    'route_prefix' => 'jobbot',            // POST /jobbot/query, /jobbot/resume
    'middleware'   => ['web', 'auth'],

    'intents_path' => null,                // null = the package's default intents
    'handlers'     => [],                  // override or add intent handlers

    'ui' => [
        'bot_name'      => env('JOBBOT_NAME', 'Job Sphere Assistant'),
        'bot_initials'  => env('JOBBOT_INITIALS', 'JS'),
        'primary_color' => '#7c3aed',
        'greeting'      => '…',
        'quick_chips'   => [
            ['label' => '🔍 Laravel Candidates', 'query' => 'Laravel developer candidates dhundo'],
            // …
        ],
    ],

    'resume' => [
        'max_size_kb'  => 5120,
        'allowed_mime' => ['pdf', 'doc', 'docx'],
        'ai_enabled'   => true,
    ],

    'cache_ttl'    => 5,                   // AI response cache, in minutes
    'search_limit' => 20,
];
```

Optional keys, with their defaults:

```php
'candidate_role' => 'Candidate',           // Spatie role given to new candidates
'models' => [
    'user'      => \App\Models\User::class,
    'candidate' => \App\Models\Candidate::class,
    'skill'     => \App\Models\Skill::class,
],
```

The default greeting, quick chips and intent patterns understand both English and Hinglish (Hindi written in English letters). Change them in the config and in `jobbot/intents.json`.

---

## Custom intents

The installer creates `jobbot/intents.json`. Each intent maps phrases to a handler:

```json
[
    {
        "key": "find_candidates",
        "patterns": ["find candidate", "search candidate", "candidate list"],
        "handler": "find_candidates"
    },
    {
        "key": "salary_check",
        "patterns": ["salary check", "show salary"],
        "handler": "salary_check"
    }
]
```

Then point the config at it:

```php
'intents_path' => base_path('jobbot/intents.json'),
```

---

## Custom handlers

Replace any built-in handler, or add a new one, with your own class.

### 1. Create the handler

```php
<?php
// app/JobBot/SalaryCheckHandler.php

namespace App\JobBot;

use Ddt\JobBot\Contracts\JobBotHandlerInterface;
use Illuminate\Http\JsonResponse;

class SalaryCheckHandler implements JobBotHandlerInterface
{
    public function handle(string $lower, string $original, mixed $user): JsonResponse
    {
        return response()->json([
            'message' => 'Here is the salary data.',
            'data'    => null,
        ]);
    }
}
```

`$lower` is the lowercased query, `$original` the query as typed and `$user` the authenticated user (or `null`).

### 2. Register it

```php
// config/jobbot.php
'handlers' => [
    'salary_check'    => \App\JobBot\SalaryCheckHandler::class,
    'find_candidates' => \App\JobBot\MyFindCandidatesHandler::class, // overrides the built-in one
],
```

### Built-in handler keys

| Key | What it does |
|---|---|
| `find_candidates` | Search candidates by skill |
| `find_jobs` | Search jobs by skill or title |
| `parse_resume` | Ask for a resume upload |
| `add_candidate` | Multi-step "add candidate" form |
| `my_profile` | Show the logged-in user's profile |
| `help` | List the available commands |
| `save_resume` | Save the parsed resume as a candidate |

---

## Database tables

The package reads these tables, which your app should already have:

```
users       — id, name, first_name, last_name, email, mobile_number, position, experience_type
candidates  — id, user_id, availability, hometown
jobs        — id, employer_id, title, location, job_type, experience, salary_min, salary_max, status, description
employers   — id, company_name
skills      — id, name
skillables  — skill_id, skillable_id, skillable_type  (polymorphic pivot)
```

---

## Server packages for resume parsing

```bash
# Ubuntu / Debian
sudo apt-get install poppler-utils antiword

# CentOS / RHEL
sudo yum install poppler-utils antiword
```

---

## Customising the UI

```bash
php artisan vendor:publish --tag=jobbot-views
```

The widget is published to `resources/views/vendor/jobbot/components/job-bot.blade.php`.

### Voice input

The microphone button records audio in the browser and sends it to a speech-to-text endpoint that is set in the widget's view. Before enabling voice input in production, publish the views and point `sendAudioToServer()` at a speech-to-text service you control, so your users' recordings go only where you expect.

---

## Publish commands

```bash
php artisan vendor:publish --tag=jobbot          # everything
php artisan vendor:publish --tag=jobbot-config   # config only
php artisan vendor:publish --tag=jobbot-views    # views only
php artisan vendor:publish --tag=jobbot-intents  # intents JSON only
```

---

## Routes

| Method | URL | Name | Purpose |
|---|---|---|---|
| POST | `/jobbot/query` | `jobbot.query` | Chat message |
| POST | `/jobbot/resume` | `jobbot.resume` | Resume upload |

Change the prefix in the config:

```php
'route_prefix' => 'chatbot',  // → /chatbot/query
```

---

## Example commands

| User types | What happens |
|---|---|
| `Find candidate with Laravel` | Candidates with the Laravel skill |
| `Find job for React` | Jobs that need React |
| `Upload resume` | Resume upload prompt |
| `Add candidate` | Step-by-step candidate form |
| `Save it` | Save the parsed resume as a candidate |
| `My profile` | Your profile details |
| `Help` | All commands |
| Anything else | AI answer through OpenRouter |

A message matches an intent when it contains one of the intent's patterns (case-insensitive), so add your own phrases to `jobbot/intents.json`.

---

## Upgrading

```bash
composer update ddt/jobbot
php artisan vendor:publish --tag=jobbot-config --force  # only if you want the new config file
```

---

## Changelog

### Laravel 12 support
- Composer constraints now allow Laravel 10, 11 and 12

### v1.0.0
- Candidate and job search
- Resume parsing with AI extraction
- Multi-step "add candidate" flow
- Voice input
- Customisable intents and handlers

---

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a pull request

Found a bug? Open an issue on [GitHub](https://github.com/vishwjeet-45/jobbot/issues).

---

## License

MIT — see the [LICENSE](LICENSE) file.

---

## Author

**Vishwjeet Kumar** — Full Stack Laravel & Vue.js Developer

- Portfolio: [www.vishwjeet.in](https://www.vishwjeet.in)
- Blog: [www.vishwjeet.in/blog](https://www.vishwjeet.in/blog)
- GitHub: [github.com/vishwjeet-45](https://github.com/vishwjeet-45)
