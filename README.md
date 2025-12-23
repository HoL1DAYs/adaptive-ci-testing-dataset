# 📊 Adaptive Testing Policy Dataset

## 📌 Overview

This dataset contains historical records of automated test executions
collected from a large-scale **CI/CD infrastructure** used by multiple
real-world software projects.\
It captures how testing environments evolve over time in response to
code changes, failures, and resource constraints, and how adaptation
decisions are taken to keep testing efficient and reliable.

The dataset is intended for research and experimentation on **machine
learning--based adaptive testing policies** and decision-making in
dynamic DevOps environments.

------------------------------------------------------------------------

## 🏗 Background

Modern software systems rely heavily on continuous integration to ensure
quality under rapid development. In the observed CI platform:

-   hundreds of projects are built and tested ежедневно,
-   code changes vary from small patches to large refactorings,
-   some modules are historically more failure-prone,
-   and testing consumes significant compute resources.

To handle this, the CI platform employs an **adaptive testing
controller** that continuously analyzes the current system state and
decides how to adjust the testing strategy for the next cycle.\
All observations and decisions are logged, forming the basis of this
dataset.

------------------------------------------------------------------------

## 🗂 Dataset Structure

Each row corresponds to **one CI test cycle (build)** for a specific
project.

  -----------------------------------------------------------------------
  Column                      Description
  --------------------------- -------------------------------------------
  project                     Identifier of the software project

  cycle_idx                   Sequential index of the test cycle within
                              the project timeline

  recent_failures             Proportion of failed tests in recent cycles
                              (0--1)

  module_risk                 Estimated failure risk of the affected
                              modules based on history (0--1)

  change_size_loc             Size of code changes in lines of code (LOC)

  test_duration_sec           Total duration of the test execution in
                              seconds

  cpu_usage                   Normalized CPU utilization during the test
                              run (0--1)

  mem_usage                   Normalized memory utilization during the
                              test run (0--1)

  action_label                Adaptation action applied by the controller
  -----------------------------------------------------------------------

The dataset is ordered by `cycle_idx` for each project, reflecting the
natural temporal evolution of CI pipelines.

------------------------------------------------------------------------

## 🎯 Adaptation Actions

The column `action_label` encodes the adaptation decision taken after
analyzing the current test cycle:

  Label   Action       Description
  ------- ------------ -------------------------------------------------------
  0       skip         Skip low-risk tests to reduce execution time and cost
  1       rerun        Rerun failed tests to confirm and localize issues
  2       scale_up     Allocate additional resources to speed up testing
  3       scale_down   Reduce allocated resources when load is low

These actions reflect common operational strategies in production CI
systems.

------------------------------------------------------------------------

## 🔁 Temporal Nature

The dataset represents **sequential CI activity over time**. This makes
it suitable for:

-   modeling test environments as data streams,
-   incremental or online learning,
-   studying concept drift in failure patterns,
-   comparing static and continuously updated policies.

------------------------------------------------------------------------

## 🧪 Intended Use

This dataset can be used to:

-   train ML classifiers,
-   train neural networks (e.g., MLP) for decision prediction,
-   evaluate adaptive policies under changing workloads,
-   analyze trade-offs between failure reduction and resource
    consumption,
-   benchmark incremental learning strategies.

------------------------------------------------------------------------

## ⚠️ Notes

-   All numeric features are normalized or scaled for practical ML
    usage.
-   The dataset aggregates information from multiple projects to capture
    diverse testing behaviors.
-   Identifiers and project names are anonymized.

------------------------------------------------------------------------

## 📄 Example Usage

``` python
import pandas as pd

df = pd.read_csv("adaptive_testing_synthetic_dataset_extended.csv")
X = df.drop(columns=["action_label"])
y = df["action_label"]
```

------------------------------------------------------------------------

## 🏁 Summary

This dataset provides a realistic view of how automated testing systems
evolve in production CI/CD environments and how adaptation decisions are
taken in response to failures, risks, and resource demands. It serves as
a benchmark for studying **data-driven adaptive testing and policy
learning** in modern software engineering.
