### Email configuration

```php
<?php
        'mail' => array(
                'fromName' => 'FROM_NAME',
                'fromEmail' => 'FROM_EMAIL',
                'smtp' => array(
                    'server' => 'SMTP_SERVER',
                    'port' => PORT_NUMBER,
                    'security' => 'tls', // Usually for gmail accounts
                    'username' => 'USERNAME',
                    'password' => 'PASSWORD',
                )
        )
?>
```