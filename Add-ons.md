Helvellyn is preconfigured to support a number of add-ons. In fact, if you deploy to Heroku these will be added automatically. If automatic deployment doesn't work, or you'd like to attach an alternative add-on, please consult the notes below.

## Email Add-ons

### SendGrid

To add SendGrid support for user emails, you only need to add two environment variables to your setup:

- SENDGRID_USERNAME
- SENDGRID_PASSWORD

## Storage Add-ons

### Cloudinary

The Cloudinary add-on is easily configured. Simply provide your Cloudinary URL as an environment variable:

- CLOUDINARY_URL