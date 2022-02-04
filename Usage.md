# Example Usage
```sh
# Monitor mode
acs monitor

# Run as root
sudo acs run

# Get all speeds
acs get speeds

# Select gov from dmenu
sudo acs set gov $(acs get available-govs --raw | dmenu)
```

# Detailed Usage
## Monitor
Monitor will not edit anything
```sh
# Show the min, max, and current cpu frequency
# along with the cpu governor
acs monitor

# A delay (in milliseconds) can be set for both monitor and run
acs monitor --delay 1000
```

<br>

## Run
Run will edit governor
```sh
# Run requires sudo because it edits the gov

# Edit speeds and shows exactly what monitor does
sudo acs run

# Shows no output but still edits speeds
sudo acs run --quiet
```

<br>

## Get

### Flags
`--raw` is the only used flag for the `get` command.

### Subcommands

### available-govs
<details><summary>more (click to expand)</summary>
<p>

Normal
```sh
~ λ acs get available-govs
performance powersave
```

Raw
```sh
~ λ acs get available-govs --raw
performance
powersave
```

</p>
</details>

### cpus
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get cpus
Name: Intel(R) Core(TM) i5-7300U CPU @ 2.60GHz
cpu0 is currently @ 589 MHz
cpu1 is currently @ 629 MHz
cpu2 is currently @ 594 MHz
cpu3 is currently @ 649 MHz
```

Raw
```sh
~ λ acs get cpus --raw
cpu0 628003
cpu1 601547
cpu2 590444
cpu3 627150
```

</p>
</details>

### freq
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get freq
CPU freq is 597 MHz
```

Raw
```sh
~ λ acs get freq --raw
597471
```

</p>
</details>

### govs
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get govs
powersave powersave powersave powersave
```

Raw
```sh
~ λ acs get govs --raw
powersave
powersave
powersave
powersave
```

</p>
</details>

### power
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get power
Lid: open Battery: 0 Plugged: false
```

Raw
```sh
~ λ acs get power --raw
open 0 false
```

</p>
</details>

### speeds
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get speeds
578444 578308 572217 579259
```

Raw
```sh
~ λ acs get speeds --raw
572773
580328
566880
579120
```

</p>
</details>

### temp
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get temp
25000 31050 20000 29050
```

Raw
```sh
~ λ acs get temp --raw
25000
32050
20000
29050
```

</p>
</details>

### turbo
<details><summary>more</summary>
<p>

Normal
```sh
~ λ acs get turbo
Turbo is enabled
```

Raw
```sh
~ λ acs get turbo --raw
true
```

</p>
</details>

<br>

## Set

### Perms
Note that all of the set commands require sudo.

### Subcommand

### available-govs
<details><summary>more (click to expand)</summary>
<p>

Normal use
```sh
sudo acs set gov performance
sudo acs set gov powersave
```

Fancy set script
```sh
sudo acs set gov $(acs get available-govs --raw | dmenu)
```

</p>
</details>

<br>

## Help
```sh
Automatic CPU frequency scaler and power saver

USAGE:
    acs <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    get        Get a specific value or status
    help       Prints this message or the help of the given subcommand(s)
    monitor    Monitor each cpu, it's min, max, and current speed, along with the governor
    run        Run the daemon, this checks and edit your cpu's speed
    set
```