## Prerequisites
You will need the following dependencies installed:
- [Maven](https://maven.apache.org/install.html) version 3.9.6 (or newer)
- [Java](https://www.oracle.com/java/technologies/downloads/) version 8 (or newer)

I was using maven version 3.9.6 and java version 21.0.2 at the time of developing this project.

## Installation
To run the full setup workflow, run:
```
git clone https://github.com/youngbryanyu/SimpliStash.git
cd SimpliStash
chmod +x setup.sh
./setup.sh
```

This will clone the repository to your local directory, then run the setup script. The setup script `setup.sh` does 2 important things:
1. Compiles the source code
2. Creates symbolic links to executables `sstash.sh` and `sstash-cli.sh`. This will allow you to run the server simply by calling `sstash` and to run the CLI simply by calling `sstash-cli` anywhere on your local machine.