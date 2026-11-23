# Integrating ONOS with Kathará

This repository provides a **multi-stage Docker image** integrating the compiled ONOS SDN controller on top of `kathara/core`.

## Get it from Docker Hub

```bash
docker pull chafiullah/kathara-onos-classic
```

You can run the container in interactive mode:

- Exposing both the Web UI (`8181`) and SSH CLI (`8101`):

  ```bash
  docker run -it --rm -p 8181:8181 -p 8101:8101 --name kathara-onos-test chafiullah/kathara-onos-classic /bin/bash
  ```

- Or exposing only the Web UI (`8181`) if you plan to access the ONOS CLI directly from inside the container:

  ```bash
  docker run -it --rm -p 8181:8181 --name kathara-onos-test chafiullah/kathara-onos-classic /bin/bash
  ```

## Build the Docker Image

Run the following command from this repository directory to build the multi-stage image from scratch:

```bash
git clone https://github.com/ONOS-resurrection-project/katharaXonos.git
cd katharaXonos
docker build -t kathara/onos-classic .
```

Once the image build completes, verify the environment using the following steps:

### 1. Launch Container Shell and Verify Connectivity

You can run the container in interactive mode:

- Exposing both the Web UI (`8181`) and SSH CLI (`8101`):

  ```bash
  docker run -it --rm -p 8181:8181 -p 8101:8101 --name kathara-onos-test kathara/onos-classic /bin/bash
  ```

- Or exposing only the Web UI (`8181`) if you plan to access the ONOS CLI directly from inside the container:

  ```bash
  docker run -it --rm -p 8181:8181 --name kathara-onos-test kathara/onos-classic /bin/bash
  ```

- Test outbound network connectivity from within the container:

  ```bash
  ping -c 3 google.com
  ```

### 2. Verify Kathará Base Networking Tools

From inside the container shell, verify that standard networking and diagnostic tools inherited from `kathara/core` are present:

```bash
# Check networking utilities
ip a
iptables --version
tcpdump --version
ping -V
```

### 3. Verify Java Runtime and Compiled ONOS Package

Check that the Java 11 JRE and compiled ONOS distribution are present (and that build-only tools like Bazel and Python 2 are not left in the final image):

```bash
# Verify Java 11 JRE
java -version
echo "$JAVA_HOME"

# Verify compiled ONOS distribution
ls -la "$ONOS_HOME"
```

### 4. Start and Test ONOS

- Run the preconfigured helper script to start the ONOS controller (honors `ONOS_APPS`, defaulting to `drivers,openflow,gui2`):

  ```bash
  start-onos
  ```

  _(To run ONOS in the background inside a detached `screen` session, e.g. from a Kathará `.startup` file:)_

  ```bash
  screen -dmS onos bash -c 'export ONOS_APPS="drivers,openflow,gui2,fwd,proxyarp" && /usr/local/bin/start-onos >/var/log/onos.log 2>&1'
  ```

- Once ONOS has booted up, open the ONOS CLI directly from inside the container:

  ```bash
  onos
  # or: onos localhost
  # or: onos onos@localhost
  ```

  _(Default credentials: username `onos`, password `rocks`)_

### 5. Access the Web GUI

Open your web browser and navigate to:

- **URL**: [http://localhost:8181/onos/ui](http://localhost:8181/onos/ui)
- **Username**: `onos` or `karaf`
- **Password**: `rocks` or `karaf`

### 6. Lab Example

Please follow this [lab-tutorial](./labs/ovs/README.md) for the LAB.

---
