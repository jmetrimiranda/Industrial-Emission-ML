# industrial-emissions-ml documentation!

## Description

This repo contain all reaseach and work about a machine learning model to predict emission poluent in mining company

## Commands

The Makefile contains the central entry points for common tasks related to this project.

### Syncing data to cloud storage

* `make sync_data_up` will use `gsutil rsync` to recursively sync files in `data/` up to `gs://dataset/data/`.
* `make sync_data_down` will use `gsutil rsync` to recursively sync files in `gs://dataset/data/` to `data/`.


