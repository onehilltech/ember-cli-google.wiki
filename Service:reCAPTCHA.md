# reCAPTCHA

## Quick Start

Get your site key from the reCAPTCHA developer portal.

    https://www.google.com/recaptcha

Update the EmberJS environment configuration file in `config/environment`
with properties for configuring reCAPTCHA for your application.

```
ENV.GoogleENV = {
  reCAPTCHA: {
    siteKey:     // site key from reCAPTCHA developer portal
  }
}
```

Add the reCAPTCHA component to the target template page.

```
{{g-recaptcha-v2 onResponse=(mut response)}}
```

In the example above, the reCAPTCHA response string will be stored in a
variable named `response`. The response string can then be sent to the server
with the rest of the request to verify the person is not a robot.

### Using invisible reCAPTCHA

## More Information

See the official [reCAPTHCA](https://www.google.com/recaptcha/intro/) documentation
for more information.