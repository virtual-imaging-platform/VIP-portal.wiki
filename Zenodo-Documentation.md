## Overview

Zenodo is an open-access research data repository. It allows researchers to:

* Deposit and preserve research outputs (data, software, reports).
* Obtain a DOI (Digital Object Identifier) to make results citable.
* Share findings under open or restricted licenses.

More information: [Zenodo Documentation](https://help.zenodo.org/)

## VIP + Zenodo: The Publication Workflow

When a computation is completed on Virtual Imaging Platform, it can be archived on Zenodo. 

This process:
* Packages raw results and execution provenance.
* Attaches metadata (title, authors, description, etc.)
* Ensures reproducibility by providing everything needed to rerun the experiment.

## The Replayer: Rerun Any Execution

The Replayer is the core tool for users. It allows an execution archived on Zenodo to be replayed on the Virtual Imaging Platform in order to verify or extend the results.

### Prerequisites

* VIP API Key: Required to interact with the platform.
* Girder API Key: Required only if the original data is stored on a Girder server.
* Python Environment: Install the required dependencies from the repository.
* How to Use the Replayer

Detailed technical scenarios and step-by-step guides are available here:
[Detailed Reproducibility Scenarios](https://github.com/virtual-imaging-platform/VIP-portal/blob/master/vip-application/src/main/resources/repro_vip.md)