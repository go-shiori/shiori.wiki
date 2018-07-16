## Where is MacOS binary ?

Since `shiori` is using SQLite, it needs to be compiled using `cgo`. Therefore, to cross compile it from Linux, we need a cross compiler for `darwin`. This is hard because we need to download XCode and Apple's GCC compiler. There are multiple guides on how to do this, however I haven't got the time to do it. For more detail, you can check this [issue](https://github.com/mozilla/masche/issues/33) which trying to do it.

## How to run `shiori` on start up ?

There are several methods to run `shiori` on start up, however the most recommended is running it as a service. For example, if you are using `systemd` :

1. Create a service unit for `systemd` at `/etc/systemd/system/shiori.service`.

    ```ini
    [Unit]
    Description=Shiori container
    After=docker.service

    [Service]
    Restart=always
    ExecStartPre=-/usr/bin/docker rm shiori-1
    ExecStart=/usr/bin/docker run \
      --rm \
      --name shiori-1 \
      -p 8080:8080 \
      -v /srv/machines/shiori:/srv/shiori \
      radhifadlillah/shiori
    ExecStop=/usr/bin/docker stop -t 2 shiori-1

    [Install]
    WantedBy=multi-user.target
    ```

2. Set up data directory

    This assumes, that the Shiori container has a runtime directory to store their
    database, which is at `/srv/machines/shiori`. If you want to modify that,
    make sure, to fix your `shiori.service` as well.

    ```sh
    install -d /srv/machines/shiori
    ```

3. Enable and start the container

    ```sh
    systemctl enable --now shiori
    ```