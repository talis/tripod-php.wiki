Performance tests in tripod include a profiler, so if they fail, you can see what's being slow.

We use [PHP Profiler](https://github.com/perftools/php-profiler?tab=readme-ov-file#php-profiler) package that supports a number of different profiler extensions.

Once you run tests, the results are saved to a JSON-lines file `./profiler/xhgui.data.jsonl`.

This file can be then imported to a GUI where it can be inspected, for example: https://github.com/perftools/xhgui

## Setup XHGUI

```sh
git clone https://github.com/perftools/xhgui.git
cd xhgui
docker compose up -d
```

Now GUI is available at http://xhgui.127.0.0.1.nip.io:8142/ or http://localhost:8142/.

## Import profiling data to XHGUI

The XHGUI repo includes `./external/import.php` script to import the data from a JSON-lines file. In the Docker Compose setup this can be done as:

```sh
docker compose run --rm -v "${DEVELOPMENT_WORK_DIR}/tripod-php:/tripod-php" xhgui php external/import.php -f /tripod-php/profiler/xhgui.data.jsonl
```
