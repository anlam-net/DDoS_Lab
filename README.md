# DDoS_Lab

A [Labtainer](https://nps.edu/web/c3o/labtainers) lab that teaches DDoS detection with the LUCID
CNN (Doriguzzi-Corin et al., "LUCID: A Practical, Lightweight Deep Learning Solution for DDoS
Attack Detection", IEEE TNSM 2020), step by step, on one CPU.

Students go through the detection pipeline one script at a time – time windows, bidirectional flows,
normalization, feature selection, shaping, training, inference and evaluation – and compare the
results of their choices in figures with 95 % confidence intervals. Six experiments compare the
normalization (none, theoretical as in the paper, global, batchnorm), the feature set (shortcut
learning on IP addresses), the number of packets per sample, a classical threshold detector, an
explanation of the model's decisions (permutation importance) and training on another network.
In the post-lab, their own model watches a server live while two attackers and a benign client
replay held-out traffic; it detects and blocks the attackers, and the student writes a
post-incident report.

The dataset is the CIC-DDoS2019 sample that the LUCID authors publish with their code
([doriguzzi/lucid-ddos](https://github.com/doriguzzi/lucid-ddos), Apache-2.0; Sharafaldin et al.,
ICCST 2019) together with a recording of the lab network (benign users, SYN and HTTP floods), the
network the post-lab defends. Source, citation and licence: `lucid-ddos/server/home_tar/data/README.txt`.

The student manual is [`lucid-ddos/docs/lucid-ddos.pdf`](lucid-ddos/docs/lucid-ddos.pdf): theory,
setup, every command with its expected output, the experiments, the post-lab and the
post-incident report. Labtainer links to it when the lab starts.

## Repository layout

| Path | Content |
| --- | --- |
| `lucid-ddos/` | The Labtainer lab (config, Dockerfiles, container home directories, assessment). See [`lucid-ddos/README.md`](lucid-ddos/README.md) |
| `tools/` | Developer tools (plain Docker): dataset recording, end-to-end checks, copying the lab into a Labtainer VM |

## Requirements

| | Minimum | Tested with |
| --- | --- | --- |
| Processor | 64-bit x86 (Intel or AMD) with VT-x / AMD-V enabled; ARM computers (e.g. Apple M-series) cannot run the Labtainer VM directly | Intel Core i9-14900HX |
| VM | 2 cores, 4 GB RAM (the computer: 8 GB RAM) | whole lab: 4 cores, 4.7 GB; heaviest parts: 2 cores, 4 GB (peak 2.1 GB used) |
| Disk | 40 GB free: the Labtainer VM (6.3 GB download, about 30 GB in use) and this lab (about 3.5 GB) | |
| Network | once, to download the VM and the lab images (about 1 GB); the lab itself runs offline | |
| Software | VirtualBox (or VMware) with the [Labtainer VM](https://nps.edu/web/c3o/virtual-machine-images) | VirtualBox 7.2, Labtainer VM 24 |

## Using the lab

Students, in the `labtainer-student` terminal of a Labtainer VM:

```bash
imodule https://github.com/anlam-net/DDoS_Lab/releases/download/imodule/imodule.tar   # once
labtainer lucid-ddos
```

As with every Labtainer lab, `labtainer lucid-ddos` downloads the container images on the first start
from the Docker Hub registry named in `config/start.config` (`REGISTRY anlamnetlab`), i.e. the
repositories `anlamnetlab/lucid-ddos.<container>.student`. Labtainer keeps using local images; after a
new version was published, students get it with Labtainer's `removelab.py`, which deletes the lab's
containers and images so that the next start pulls the new ones (`-r` also drops Labtainer's cached
copy of `start.config`):

```bash
stoplab lucid-ddos             # saves the work in ~/labtainer_xfer/lucid-ddos
removelab.py lucid-ddos        # deletes the containers (the lab work) and the images of the lab
labtainer -r lucid-ddos
```

Instructors put the submitted archives (`<student>.lucid-ddos.lab`) in `~/labtainer_xfer/lucid-ddos` and run,
in the `labtainer-instructor` terminal:

```bash
gradelab lucid-ddos            # one Y/N column per checkpoint of the lab, and the quiz scores
python3 tools/time_report.py ~/labtainer_xfer/lucid-ddos --out times.csv --runs runs.csv
                               # start and end of the lab, minutes to every checkpoint, training/inference time;
                               # 'verified' compares them with Labtainer's own record of every command
```

Lab developers, to work on the lab in a Labtainer VM:

```bash
tools/push_to_vm.sh            # copy lucid-ddos/ into the VM's labtainer/trunk/labs
# inside the VM:
cd $LABTAINER_DIR/scripts/labtainer-student && rebuild lucid-ddos
```

## Developer tools (plain Docker, also run by CI)

```bash
tools/static_checks.py         # syntax, secrets, English only, Labtainer layout, labedit rules, dataset
tools/build_images.sh          # developer images lucid-server, lucid-attacker, lucid-ethtool
tools/check_lab.sh             # whole pipeline on 1 CPU: stage checks, determinism, normalization, classical, explanation
tools/lab_sheet.sh             # every command of the manual on 1 CPU; all 23 runs must match the reference results
tools/train_default_model.sh   # model for the post-lab test
tools/postlab_live.sh          # post-lab: detection, blocking and report checks
tools/time_report.py <folder>     # instructor: times, checkpoints and quiz scores of all submissions -> CSV,
                                  #   cross-checked against Labtainer's own capture (column verified)
tools/build_lab_dataset.sh     # downloads the CIC-DDoS2019 sample, re-records the lab network (about 20 minutes)
```

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request: static checks, the lab pipeline,
the whole lab sheet against the reference results (and the CPU it ran on) and the post-lab. It does
not build or publish the Labtainer images or the imodule; they are published with Labtainer's own
tools (next section).

## Publishing a new version

The lab is published as the Labtainer Lab Designer User Guide describes it (sections 9 and 10.5.2,
"Create a new lab"), with Labtainer's own tools, from a Labtainer VM with the designer tools
(`update-designer.sh`), by a Docker Hub user with write access to the four repositories
`anlamnetlab/lucid-ddos.server.student`, `.attacker1.student`, `.attacker2.student` and
`.client.student`:

```bash
# once: the labs directory of the VM becomes a git repository of its own (create-imodules.sh
# packs the labs tracked in it)
cd $LABTAINER_DIR/labs && git init
# every version: copy the lab in (tools/push_to_vm.sh from this repository), clean and commit it
cd $LABTAINER_DIR/labs/lucid-ddos && cleanlab4svn.py
cd $LABTAINER_DIR/labs && git add lucid-ddos && git commit -m "lucid-ddos <version>"
# build the images and push them to the registry of config/start.config (REGISTRY anlamnetlab):
# <REGISTRY>/lucid-ddos.<container>.student, tags latest and base_image<id>
cd $LABTAINER_DIR/distrib && ./publish.py -d -l lucid-ddos
# the imodule (config/, instr_config/, docs/ of the lab): $LABTAINER_DIR/imodule.tar
create-imodules.sh
```

Then upload `$LABTAINER_DIR/imodule.tar` to the GitHub release `imodule` of this repository (the URL
students give to `imodule`). Use `-d`: the lab names its registry in `start.config`, and Labtainer's test
registry (Lab Designer User Guide, section 9.2) applies only to labs without a `REGISTRY` entry.

## License

The lab is licensed under the [MIT License](LICENSE). Parts from other projects keep their own terms:
the CIC-DDoS2019 sample in `lucid-ddos/server/home_tar/data/` comes from the LUCID repository
(Apache-2.0, `LICENSE-lucid-ddos.txt` next to it; citation in `README.txt`), and the files generated from
Labtainer's templates (the Dockerfiles in `lucid-ddos/dockerfiles/`, `lucid-ddos/instr_config/pregrade.sh`)
follow the terms of the Labtainer framework of the Naval Postgraduate School.
