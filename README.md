# toSend Laravel SDK

Official Laravel SDK for [toSend](https://tosend.com), a transactional email service for apps, websites and agencies.

## What is toSend?

toSend is a transactional email service, in the same category as Postmark, Mailgun, SendGrid and Resend. It delivers the email your app sends, such as password resets, receipts and notifications. It also sends marketing email, such as newsletters, to people who opted in. You can send through the REST API, an SMTP relay, or the free FluentSMTP plugin on WordPress. toSend is built by WPManageNinja, the team behind FluentSMTP, FluentCRM and Fluent Forms.

- One plan with every feature included: verified domains, 14-day searchable logs, automatic suppressions and signed webhooks
- A workspace for each project or client, with its own domains, API keys and sending reputation (the API calls a workspace a team)
- Official SDKs for [Node.js](https://github.com/tosend/tosend-node), [Python](https://github.com/tosend/tosend-python), [Go](https://github.com/tosend/tosend-go), [PHP](https://github.com/tosend/tosend-php) and [Laravel](https://github.com/tosend/tosend-laravel)
- A hosted [MCP server](https://tosend.com/docs/guide/mcp/) to manage your account from Claude, ChatGPT or any MCP client
- Data [stored in the EU](https://tosend.com/eu/)

To send email you need an API key from the [dashboard](https://dash.tosend.com) and a verified sending domain.

[Website](https://tosend.com) · [Docs](https://tosend.com/docs/) · [API reference](https://tosend.com/docs/api/introduction/) · [Pricing](https://tosend.com/pricing/)

## Features

- A Laravel mail driver: set `MAIL_MAILER=tosend` and your existing Mailables and notifications send through toSend
- Send one email, or up to 100 in one batch request
- To, CC and BCC with up to 50 recipients per email, plus reply-to and custom headers
- File attachments and inline images, up to 10 MB per email
- A plain-text version is generated for you when you send only HTML
- Account info: status, credit balance, send rate and the verification status of each domain
- An Admin API client (`ToSendAdmin`) for agencies and platforms: create a workspace for each client, add domains and read their DNS records, create sending keys, manage webhooks and suppressions, and read email logs
- A `ToSend` facade, and `Email` and `Attachment` objects to build a message step by step
- `ToSendException` with `isValidationError()`, `isAuthenticationError()` and `isRateLimitError()` checks
- A `ToSendClient` contract you can mock in tests
- Laravel 10, 11, 12 or 13 on PHP 8.1 or higher

## Requirements

- PHP 8.1 or higher
- Laravel 10.x, 11.x, 12.x, or 13.x

## Installation

```bash
composer require tosend/tosend-laravel
```

## Configuration

Add your API key to your `.env` file:

```env
TOSEND_API_KEY=tsend_your_api_key
```

Optionally publish the config file:

```bash
php artisan vendor:publish --tag=tosend-config
```

### Configuration Options

```php
// config/tosend.php
return [
    'api_key' => env('TOSEND_API_KEY'),
    'admin_key' => env('TOSEND_ADMIN_KEY'), // optional, only for the Admin API client
    'api_url' => env('TOSEND_API_URL', 'https://api.tosend.com'),
    'from' => [
        'address' => env('TOSEND_FROM_ADDRESS'),
        'name' => env('TOSEND_FROM_NAME'),
    ],
    'timeout' => env('TOSEND_TIMEOUT', 30),
];
```

## Usage

### Using the Facade

```php
use ToSend\Laravel\Facades\ToSend;

$response = ToSend::send([
    'from' => ['email' => 'hello@yourdomain.com', 'name' => 'Your App'],
    'to' => [['email' => 'user@example.com']],
    'subject' => 'Welcome!',
    'html' => '<h1>Hello World</h1>',
]);

echo $response->messageId;
```

### Using Dependency Injection

```php
use ToSend\Laravel\Contracts\ToSendClient;

class EmailController extends Controller
{
    public function send(ToSendClient $tosend)
    {
        $response = $tosend->send([
            'from' => ['email' => 'hello@yourdomain.com'],
            'to' => [['email' => 'user@example.com']],
            'subject' => 'Hello!',
            'html' => '<p>Welcome to our app!</p>',
        ]);

        return $response->messageId;
    }
}
```

### Using the Email Builder

```php
use ToSend\Laravel\Facades\ToSend;
use ToSend\Laravel\Data\Email;
use ToSend\Laravel\Data\Attachment;

$email = Email::make(
    from: ['email' => 'hello@yourdomain.com', 'name' => 'Your App'],
    subject: 'Your Invoice'
)
    ->to(['email' => 'user@example.com', 'name' => 'John Doe'])
    ->to('another@example.com')
    ->cc('manager@example.com')
    ->bcc(['email' => 'archive@example.com'])
    ->html('<h1>Invoice Attached</h1>')
    ->text('Invoice Attached')
    ->attach(Attachment::fromPath('/path/to/invoice.pdf'));

$response = ToSend::send($email);
```

### Batch Sending

```php
use ToSend\Laravel\Facades\ToSend;

$response = ToSend::batch([
    [
        'from' => ['email' => 'hello@yourdomain.com'],
        'to' => [['email' => 'user1@example.com']],
        'subject' => 'Hello User 1',
        'html' => '<p>Welcome!</p>',
    ],
    [
        'from' => ['email' => 'hello@yourdomain.com'],
        'to' => [['email' => 'user2@example.com']],
        'subject' => 'Hello User 2',
        'html' => '<p>Welcome!</p>',
    ],
]);

// Check results
echo "Sent: " . $response->successCount();
echo "Failed: " . $response->failedCount();

foreach ($response->results as $result) {
    if ($result->isSuccess()) {
        echo "Sent: " . $result->messageId;
    } else {
        echo "Failed: " . $result->message;
    }
}
```

### Account Information

```php
use ToSend\Laravel\Facades\ToSend;

$info = ToSend::getAccountInfo();

echo $info->id;
echo $info->status;           // 'active'
echo $info->creditBalance;    // null means the account does not consume credits
echo $info->limitPerSecond;

foreach ($info->domains as $domain) {
    echo $domain->domainName . ': ' . $domain->verificationStatus;
}

// Get only verified domains
$verified = $info->verifiedDomains();
```

## Admin API

`ToSend\Laravel\ToSendAdmin` is a separate client for the [Admin API](https://tosend.com/docs/api/admin-api). It takes an admin key (`tsend_admin_...`) and refuses a sending key at construction. Each call needs the matching [scope](https://tosend.com/docs/api/admin-api#scopes) on the key; a missing one throws a `403` whose `getErrorCode()` is `insufficient_scope`.

Admin keys are created on your main account in the dashboard, under **API Keys** → **Admin API**. Add yours to `.env`:

```env
TOSEND_ADMIN_KEY=tsend_admin_your_key
```

```php
use ToSend\Laravel\ToSendAdmin;

$admin = app(ToSendAdmin::class);

// Act on one of your client teams (sends X-Account-Id)
$client = $admin->forAccount(4203);

$domain = $client->createDomain('client.example.com');
$detail = $client->getDomain($domain['id']);
print_r($detail['dns_records']['dkim']); // show these records to your client

// Needs api_keys:write and emails:send
$key = $client->createSendingKey('Client: Acme Corp');
echo $key['api_key']; // returned once, store it now

// Needs emails:send
$client->send([
    'from'    => ['email' => 'hello@client.example.com'],
    'to'      => [['email' => 'user@example.com']],
    'subject' => 'Hi',
    'html'    => '<p>Hello</p>',
]);
```

Also available: `getInfo`, `listDomains`, `deleteDomain`, `listEmails`, `getEmail`, `listSuppressions`, `deleteSuppression`, `listWebhooks`, `createWebhook`, `updateWebhook`, `deleteWebhook`, `listSendingKeys`, `deleteSendingKey`, `listTeams`, `createTeam` (`createTeam('Acme', 'eu-central-1')` for an EU team; the region can't be changed later), `updateTeam` and `batch`. List methods take `page` and `per_page` and return `data`, `total`, `page` and `per_page`. Resolving `ToSendAdmin` without `TOSEND_ADMIN_KEY` set throws a `ToSendException`; the sending client is unaffected.

## Laravel Mail Integration

Use toSend as your Laravel mail driver:

### Configure Mail Driver

```env
MAIL_MAILER=tosend
TOSEND_API_KEY=tsend_your_api_key
TOSEND_FROM_ADDRESS=hello@yourdomain.com
TOSEND_FROM_NAME="Your App"
```

```php
// config/mail.php
'mailers' => [
    'tosend' => [
        'transport' => 'tosend',
    ],
],
```

### Send with Laravel Mail

```php
use Illuminate\Support\Facades\Mail;

// Using a Mailable
Mail::to('user@example.com')->send(new WelcomeEmail());

// Using the mail facade directly
Mail::mailer('tosend')
    ->to('user@example.com')
    ->send(new WelcomeEmail());
```

### Create a Mailable

```php
namespace App\Mail;

use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Mail\Mailables\Attachment;

class WelcomeEmail extends Mailable
{
    public function envelope(): Envelope
    {
        return new Envelope(
            from: new \Illuminate\Mail\Mailables\Address('hello@yourdomain.com', 'Your App'),
            subject: 'Welcome to Our App',
        );
    }

    public function content(): Content
    {
        return new Content(
            view: 'emails.welcome',
        );
    }

    public function attachments(): array
    {
        return [
            Attachment::fromPath('/path/to/file.pdf'),
        ];
    }
}
```

## Attachments

### From File Path

```php
use ToSend\Laravel\Data\Attachment;

$attachment = Attachment::fromPath('/path/to/document.pdf');

// With custom name and type
$attachment = Attachment::fromPath(
    path: '/path/to/document.pdf',
    name: 'custom-name.pdf',
    type: 'application/pdf'
);
```

### From Content

```php
$attachment = Attachment::fromContent(
    content: $pdfContent,
    name: 'report.pdf',
    type: 'application/pdf'
);
```

### From Base64

```php
$attachment = Attachment::fromBase64(
    base64Content: $base64String,
    name: 'image.png',
    type: 'image/png'
);
```

### Inline Images

Pass a `contentId` and reference it from the HTML with `cid:`:

```php
$logo = Attachment::fromPath('/path/to/logo.png', contentId: 'logo@yourdomain.com');
// HTML: <img src="cid:logo@yourdomain.com">
```

With Laravel's mail driver, `$message->embed()` and `embedData()` in your views just work: the images are sent inline.

## Error Handling

```php
use ToSend\Laravel\Facades\ToSend;
use ToSend\Laravel\Exceptions\ToSendException;

try {
    $response = ToSend::send([
        'from' => ['email' => 'hello@yourdomain.com'],
        'to' => [['email' => 'user@example.com']],
        'subject' => 'Hello',
        'html' => '<p>Hello</p>',
    ]);
} catch (ToSendException $e) {
    // Get error message
    echo $e->getMessage();

    // Get HTTP status code
    echo $e->getCode();

    // Get validation errors
    $errors = $e->getErrors();

    // Check error type
    if ($e->isValidationError()) {
        // Handle validation error (422)
    }

    if ($e->isAuthenticationError()) {
        // Handle auth error (401/403)
    }

    if ($e->isRateLimitError()) {
        // Handle rate limit (429)
    }
}
```

## Testing

For testing, you can mock the toSend client:

```php
use ToSend\Laravel\Contracts\ToSendClient;
use ToSend\Laravel\Data\EmailResponse;

public function test_sends_welcome_email()
{
    $mock = $this->mock(ToSendClient::class);

    $mock->shouldReceive('send')
        ->once()
        ->andReturn(new EmailResponse(messageId: 'test-message-id'));

    // Your test code...
}
```

Or use a custom base URL for testing:

```env
# .env.testing
TOSEND_API_URL=http://localhost:8080
```

## MCP server

toSend has a hosted [MCP](https://modelcontextprotocol.io) server, so an AI assistant or coding agent can work with a toSend account directly. It can add a domain and list the DNS records that are missing, create a sending key, look up whether an email was delivered, and list bounces and suppressions. There is nothing to install.

| Setting | Value |
|---|---|
| Server URL | `https://mcp.tosend.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You approve the connection in the toSend dashboard and choose the workspace and permissions |

Claude Code:

```bash
claude mcp add --transport http tosend https://mcp.tosend.com/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "tosend": { "url": "https://mcp.tosend.com/mcp" }
  }
}
```

Claude, ChatGPT and VS Code are covered in the [MCP guide](https://tosend.com/docs/guide/mcp/).

## API limits and behaviour

| | |
|---|---|
| Base URL | `https://api.tosend.com` |
| Sending key | Starts with `tsend_`. Create it in the [dashboard](https://dash.tosend.com/app/api-keys). It can be restricted to one sending domain |
| Admin key | Starts with `tsend_admin_`. Used only by the Admin API client |
| From address | Must use a domain you have verified in toSend |
| Recipients | Up to 50 per email across `to`, `cc` and `bcc` |
| Attachments | Up to 10 MB per email in total |
| Batch | Up to 100 emails per request |
| Rate limit | The API returns `429` with a `Retry-After` header. Wait that long, then send the same request again |
| SMTP | `smtp.tosend.com` on port 465 (SSL/TLS) or 587 (STARTTLS), if you prefer SMTP to the API |

Full details are in the [API reference](https://tosend.com/docs/api/introduction/).

## License

MIT
