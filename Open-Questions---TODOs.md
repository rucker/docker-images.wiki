## Tests:
- Should tests always destroy and recreate the image, or should destroying the image be up to the user when the Dockerfile has been updated?  Is there some third option?

## Rake:
- Handle arbitrary args from the user, e.g. `rake ubuntu_dev:run -w /some/dir`