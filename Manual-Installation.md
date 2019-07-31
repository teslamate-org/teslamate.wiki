### Manual Installation

1. Install PostgreSQL and create a database (e.g. `teslamate`)
2. Install Grafana with the following plugins: `pr0ps-trackmap-panel` and
   `natel-discrete-panel`. Then [import](#grafana/dashboards) the dashboard JSON files.
3. _Optional:_ Install [mosquitto](https://mosquitto.org/) or another MQTT broker
4. Compile and build TeslaMate:

   **Requirements**

   - Elixir ([Installing Elixir](https://elixir-lang.org/install.html))
   - Node.js with npm or yarn

   Clone the repository and then build the release:

   ```bash
   mix deps.get --only prod
   MIX_ENV=prod mix compile

    # a) with yarn
    (cd assets && yarn install && yarn deploy)

    # b) with npm
    npm install --prefix ./assets && npm run deploy --prefix ./assets

    mix phx.digest
    MIX_ENV=prod mix release
   ```

   Before the first application startup run the database migrations:

   ```bash
    _build/prod/rel/teslamate/bin/teslamate eval "TeslaMate.Release.migrate"
   ```

   Afterwards start the application regularly:

   ```bash
    _build/prod/rel/teslamate/bin/teslamate start
   ```

Finally, import the dasboards.

### Importing Dashboards

1.  Visit [localhost:3000](http://localhost:3000) and log in.

2.  Create a data source

    With a `docker-compose.yml` like above the data source configuration would
    look like this:

    ```
    Type: PostgreSQL
    Name: TeslaMate
    Host: db
    Database: teslamate
    User: teslamate  Password: secret
    SSL-Mode: disable
    Version: 10
    ```

3.  Clone this repository and `cd` into it:

    ```bash
    git clone https://github.com/adriankumpf/teslamate.git
    cd teslamate
    ```

4.  [Manually import](https://grafana.com/docs/reference/export_import/#importing-a-dashboard)
    the dashboard [files](dashboards) or setup `wizzy`:

    Download and install wizzy

    ```bash
    npm install -g wizzy
    ```

    Configure grafana properties

    ```bash
    wizzy init
    wizzy set grafana url http://localhost:3000
    wizzy set grafana username admin
    wizzy set grafana password admin
    ```

    Export the dashboards to Grafana

    ```bash
    for d in grafana/dashboards/*.json; do wizzy export dashboard $(basename $d .json); done
    ```

5.  _Optional:_ To permanently switch a dashboard to **Miles and Fahrenheit** change the
    variables via the respective dropdown menus, hit the save button and enable
    the `Save current variables` switch.

### Upgrading

Pull the new changes from the git repository then build the new release as
described [here](#manual-installation).

If an upgrade requires to run new database migrations continue with the
following command:

```bash
 _build/prod/rel/teslamate/bin/teslamate eval "TeslaMate.Release.migrate"
```

Finally, re-import the dashboards.

