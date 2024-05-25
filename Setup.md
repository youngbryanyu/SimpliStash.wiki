To run the full setup workflow, run:
```
git clone https://github.com/youngbryanyu/SimpliStash.git
cd SimpliStash
chmod +x setup.sh
./setup.sh
```

This will clone the repository to your local directory, then run the setup script. The setup script `setup.sh` does 2 important things:
1. Compiles the source code
2. Creates symbolic links to executables. This will allow you to run the server simply by calling `sstash` and to run the CLI simply by calling `sstash-cli` anywhere on your local machine.