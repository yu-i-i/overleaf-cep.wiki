## Environment Variables

In addition to the [environment variables used in upstream Overleaf Server CE](https://docs.overleaf.com/on-premises/configuration/overleaf-toolkit/environment-variables),
the following variables has been added in Extended CE:

- `MAX_UPLOAD_SIZE`
    * Specifies the maximum size of an uploaded project or file, in MB. The default value is 50 MB.
- `OVERLEAF_EMAIL_SMTP_PASS_FILE`
    * Used to provide the email password from a file rather than directly via the environment variable `OVERLEAF_EMAIL_SMTP_PASS`. Useful when used with Docker Compose secrets.
