<h1 align="center">Esko Automation Engine - Prepress Workflow Automation Server for Windows 10/11</h1>

<p align="center"><i>Esko Automation Engine is a prepress automation server that coordinates job tickets, file normalization, imposition planning, and output routing for packaging and label production. It is typically deployed by prepress teams, production managers, and packaging converters who need to move files through a controlled pipeline without manual handoffs.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3178c6?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Esko Automation Engine on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rockdev4154.github.io/esko-automation-engine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Esko Automation Engine

Esko Automation Engine is a workflow automation server from Esko, the packaging and label prepress vendor, that runs on Windows and orchestrates the steps between receiving artwork and sending it to an output device. Its distinguishing idea is the job ticket: instead of operators manually opening each file in a series of separate applications, a ticket describes what should happen to the job, and the server executes that sequence according to rules.

It was built for production environments where PDF, native layout files, and structured packaging data arrive from many sources and must be checked, normalized, imposed, and routed consistently. On a Windows machine it sits behind the tools designers and operators already use, receiving files from design applications and hot folders, and handing finished output to proofers, CTP devices, and digital presses.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, 21H2 or later) | Windows 11 (64-bit) |
| CPU | Quad-core 2.5 GHz | 8-core or higher, 3.0 GHz+ |
| RAM | 16 GB | 32 GB or more |
| Network | 1 Gbps Ethernet | 10 Gbps Ethernet with redundant links |
| Storage | 500 GB SSD for system and jobs | 1 TB+ NVMe SSD plus separate job volume |
| Product-specific | Esko server license and Automation Engine installer | Additional client licenses and a dedicated SQL database instance |

## What It Does

* Accepts incoming jobs from hot folders, watched directories, and connected client applications.
* Normalizes incoming PDF and native artwork files against prepress rules before production.
* Reads job tickets and executes their step sequences in order, pausing where operator approval is defined.
* Builds imposition layouts from step-and-repeat and signature definitions for labels and packaging.
* Routes finished jobs to designated proofers, CTP devices, or digital presses based on ticket rules.
* Reports job status, errors, and step timing back to the operator console and log files.
* Retains job history and step output so a failed run can be diagnosed and repeated.

## Why It's Useful

Anyone who has worked in a prepress department knows the drill of opening files one by one to check fonts, images, bleed, and color, then saving a normalized copy, then setting up the imposition, then choosing the right output device. Each of those steps is small, but across a day of jobs they add up, and a single skipped step can send the wrong version to a press. Automation Engine turns that sequence into a ticket, so the same steps run every time and the operator only steps in where a decision is genuinely needed.

Packaging work makes this harder than ordinary commercial print. Jobs arrive from multiple design applications, sometimes with layers that need to be handled differently for print and for finishing, and they often need to be repeated on a fixed layout with fixed marks. Doing that by hand on every job is where errors creep in. Having the server apply the same normalization and imposition logic to every file removes a whole class of avoidable mistakes.

The other thing it does is make the production floor visible. When files move through a ticket, you can see which step a job is on, which jobs are waiting, and which ones failed and why. That is far more useful than a shared folder of PDFs with names like "final_v3_USE THIS ONE.pdf".

## Getting Started

1. Run the Esko Automation Engine installer on the Windows server, accept the default install path, and let the setup wizard finish.
2. Open the Automation Engine Administrator and point the server at a SQL database instance, either local or on a dedicated database host.
3. In the administrator, open Settings > Folders and set the Input and Output job folders to paths on the fast job drive, not the system drive.
4. Activate your server license and assign the client licenses for the operators who will submit and monitor jobs.
5. Create a simple test ticket with one step, such as a normalize-to-PDF action, and drop a sample file into the input hot folder.
6. Confirm the job appears in the operator console, completes, and produces the expected output in the output folder before building more complex tickets.

## Common Tasks

**Normalize a batch of incoming artwork.** Drop the files into the configured input hot folder and let the ticket's normalize step run. The operator console shows each file as it moves through the step, and failures are flagged with the reason.

**Set up a step-and-repeat imposition.** Open the imposition editor from the ticket, load the label or carton layout, define the repeat count and gaps, and save it as a reusable layout. Attach that layout to the ticket so every job using it gets the same arrangement.

**Route output to a specific press.** In the ticket's output step, select the target device from the list of configured proofers, CTP devices, or digital presses. Jobs submitted against that ticket go to that device without further operator input.

**Check why a job failed.** Open the job in the operator console, expand the failed step, and read the error detail. Correct the source file or the ticket step, then resubmit the job from the same entry rather than starting over.

## FAQ

### Can Esko Automation Engine run on the same machine as the design applications?

It can, but it is usually better to keep the server on its own machine or VM. Automation Engine is a server process that handles job queues and output routing, and separating it from workstations keeps both sides responsive.

### Does the server need an internet connection to work?

No. Day-to-day job processing happens on the local network. An internet connection is only needed for license activation, updates, and vendor support sessions.

### Can multiple operators submit jobs at the same time?

Yes. The server is designed for concurrent submissions from client workstations and hot folders, and the job queue manages the ordering and resource use across those jobs.

### What happens to a job if a step fails partway through?

The job stops at the failed step and is held in the queue with an error state. Completed steps are retained, so after you correct the cause you can resume from the failure point instead of reprocessing from the beginning.

## Notes

Esko Automation Engine is a commercial product of Esko. Windows is a trademark of Microsoft Corporation. Feature availability and hardware guidance depend on the licensed edition and the Esko release you install.