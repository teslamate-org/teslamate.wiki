### Manual Installation

1. Install PostgreSQL and create a database (e.g. `teslamate`)
2. Install Grafana with the following plugins: `pr0ps-trackmap-panel` and
   `natel-discrete-panel`. Then [import](#importing-dashboards) the dashboard JSON files.
3. _Optional:_ Install [mosquitto](https://mosquitto.org/) or another MQTT broker
4. Compile and build TeslaMate:

   **Requirements**

   - Elixir ([Installing Elixir](https://elixir-lang.org/install.html))
   - Node.js with npm or yarn

   Clone the repository and build the release:

   ```bash
    git clone https://github.com/adriankumpf/teslamate.git
    cd teslamate

    # Check out latest stable release
    latesttag=$(git describe --tags)
    git checkout ${latesttag}

    mix deps.get --only prod
    MIX_ENV=prod mix compile

    # a) with yarn
    (cd assets && yarn install && yarn deploy)

    # b) with npm
    npm install --prefix ./assets && npm run deploy --prefix ./assets

    mix phx.digest
    MIX_ENV=prod mix release
   ```
   Set the necessary [environment variables](https://github.com/adriankumpf/teslamate#configuration).

   Before the first application startup run the database migrations:

   ```bash
    _build/prod/rel/teslamate/bin/teslamate eval "TeslaMate.Release.migrate"
   ```

   Afterwards start the application regularly:

   ```bash
    _build/prod/rel/teslamate/bin/teslamate start
   ```

### Importing Dashboards

1.  Visit [localhost:3000](http://localhost:3000) and log in.

2.  Create a data source with the name "TeslaMate":

    ```
    Type: PostgreSQL
    Default: YES
    Name: TeslaMate 
    Host: localhost
    Database: teslamate
    User: teslamate  Password: secret
    SSL-Mode: disable
    Version: 10
    ```

4.  [Manually import](https://grafana.com/docs/reference/export_import/#importing-a-dashboard)
    the dashboard [files](https://github.com/adriankumpf/teslamate/tree/master/grafana/dashboards) or setup `wizzy`:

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

### Upgrading

Pull the new changes from the git repository then build the new release as
described [above](#manual-installation).

If an upgrade requires to run new database migrations continue with the
following command:

```bash
 _build/prod/rel/teslamate/bin/teslamate eval "TeslaMate.Release.migrate"
```

Finally, re-import the dashboards.

