### Email configuration

```php
<?php
return [
    'mail' => [
        'fromName' => 'FROM_NAME',
        'fromEmail' => 'FROM_EMAIL',
        'smtp' => [
            'server' => 'SMTP_SERVER',
            'port' => PORT_NUMBER,
            'security' => 'tls', // Usually for gmail accounts
            'username' => 'USERNAME',
            'password' => 'PASSWORD',
        ]
    ]
];
?>
```