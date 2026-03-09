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

The XHGUI repo includes `./external/import.php` script to import the data from a JSON-lines file:

```sh
php external/import.php -f <file_path>
```

In the Docker Compose setup this can be done as:

```sh
docker compose run --rm -v "$PWD:/tripod" xhgui php external/import.php -f /tripod/profiler/xhgui.data.jsonl
```

### Importing profiling data from CircleCI artifact

1. From the CircleCI job, Artifacts tab, download `xhgui.data.jsonl` under `profiler`.
2. Run import:

    ```sh
    # Change into the folder where artifact was downloaded to
    cd "$HOME/Downloads"
    # Import the file (the browser is likely to rename it to `xhgui.data.txt`
    docker compose run --rm -v "$PWD:/profiler" xhgui php external/import.php -f /profiler/xhgui.data.txt
    ```