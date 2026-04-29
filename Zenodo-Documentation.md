## Overview

The [Complementary Tools](https://github.com/virtual-imaging-platform/Complementary-tools) project enables a seamless bridge between the Virtual Imaging Platform (VIP) and Zenodo. This integration ensures that scientific computations are not just performed, but also preserved and made reproducible for the entire community.
LInk to the project: https://github.com/virtual-imaging-platform/Complementary-tools

## What is Zenodo?

[Zenodo](https://zenodo.org/) is an open-access research data repository. It allows researchers to:

    Deposit and preserve research outputs (data, software, reports).

    Get a DOI (Digital Object Identifier) to make results citeable.

    Share findings under open or restricted licenses.

    More info: [Zenodo Documentation](https://help.zenodo.org/)

## VIP + Zenodo: The Publication Workflow

When a computation is finished on VIP, it can be archived on Zenodo. This process:

    Packages raw results and execution provenance.

    Attaches Metadata (Title, Authors, Description,...)

    Ensures Reproducibility by providing everything needed to rerun the experiment.

## The Replayer: Rerun any Execution

The Replayer is the core tool for users. It allows you to take an execution archived on Zenodo and "replay" it on the VIP platform to verify or extend results
Prerequisites

    VIP API Key: Required to interact with the platform.

    Girder API Key: Required only if the original data is stored on a Girder server.

    Python Environment: Install dependencies from the repository.

## How to use the Replayer

You can find detailed technical scenarios and step-by-step guides here:
[Detailed Reproducibility Scenarios](https://github.com/virtual-imaging-platform/VIP-portal/blob/master/vip-application/src/main/resources/repro_vip.md)


