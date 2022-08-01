## Producer

### Options description

    -h, --help

Show help message and exit.

    -H, --host      <address>

Host address of the target clause consumer.

    -P, --port

Port of the target clause consumer.\
Default: `34312`

    -s, --solver    <solver.so>

Path to an IPASIR solver shared library.

    -i, --instance  <instance.cnf[.xz]>

Path to a DIMACS CNF instance file, or `-` for standard input. Also allows the use of compressed instances.

    -p, --proof     <proof.drat>

Path to DRAT proof, or `-` for standard input.

    --no-wait

Start solving immediately, do not wait until consumer is ready.\
Default: `false`

### Example usage

Using a live solver:

    luwae@luwae-note:~$ sat_prod --host 127.0.0.1 --port 34312 --solver libcadical.so --instance ortholatin-7.cnf.xz

Using a proof to replay:

    luwae@luwae-note:~$ sat_prod --host 127.0.0.1 --port 34312 --proof proof.drat



## Consumer

The consumer has two modes: external and embedded. In external mode, the consumer waits to receive clauses from a producer that is started externally. In embedded mode, the consumer starts and connects to its own producer. This section describes the options that may be used in each mode.

### Options description

#### Common options

    -h, --help

Show help message and exit.

    -i, --instance  <instance.cnf[.xz]>

Path to a DIMACS CNF instance file. Note that this option is required even in external mode and with a proof, as the instance is used to calculate the initial layout.

    --no-gui

Run the application without the graphical components.\
Default: `false`

    -o, --out       <output.ogv>

Path where the animation is stored. The path should include curly braces to insert a video number.\
Default: `~/satviz/recordings/<timestamp>video-{}.ogv`

    -b, --buffer    <buffer size>

Initial buffer size. The buffer size determines how many clauses are processed in each frame.

    -w, --weight    <CONSTANT, RECIPROCAL, EXPONENTIAL>

Weight factor for the edges of added clauses.
 * `CONSTANT`: All clauses have the same weight.
 * `RECIPROCAL`: The weight of a clause is inversely proportional to its length. (longer clauses have less weight)
 * `EXPONENTIAL`: The weight of a clause is inversely proportional to two to the power of its length. (longer clauses have less weight)

Default: `RECIPROCAL`

    -W, --window    <window size>

Initial heatmap window size. This describes how many of the most recent clauses are used to calculate the heatmap.\
Default: `1000`

    -c, --colors    <color>

Initial colors for the heatmap gradient (cold color and hot color). For further customization options (edges, background, ...) use a config file.\
Default: `"#388be8:#ff9139"`

    --start-rec

Start recording the animation immediately.\
Default: `false`

    --video-timeout <timeout>

Amount of seconds to record, if `--no-gui` is set. This option is needed because the animation cannot be controlled via the GUI.\
Default: `60`

#### External-mode options

    external

To start the consumer in external mode, add `external` after all common options. After this, you may add the following producer options:
 * `-P, --port`

#### Embedded-mode options

    embedded        <options>

To start the consumer in embedded mode, add `embedded` after all common options. After this, you may add the following producer options:
 * `-s, --solver`
 * `-p, --proof`

Exactly one of these options must be specified. Note that the instance file does not have to be specified twice.

#### Config options

    config          <config.json>

It is possible to load a configuration from a config file. The config file can describe external and embedded modes of operation. All other arguments on the command line will be ignored.\
You can create a config file by clicking on the **_Save Settings_** Button in the configuration GUI window.

### Example usage

Using an external producer:

    luwae@luwae-note:~$ satviz --instance ortholatin-7.cnf.xz --weight EXPONENTIAL external

Using an embedded producer:

    luwae@luwae-note:~$ satviz --instance ortholatin-7.cnf.xz --colors "#000000:#ffffff" embedded --proof proof.drat

Using a config file (external or embedded):

    luwae@luwae-note:~$ satviz config config.json
