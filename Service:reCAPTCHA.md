# reCAPTCHA

## Usage

First, get your site key from the reCAPTCHA developer portal.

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

## More Information

See the official [reCAPTHCA](https://www.google.com/recaptcha/intro/) documentation
for more information.