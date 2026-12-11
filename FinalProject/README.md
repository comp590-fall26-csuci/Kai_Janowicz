# COMP 590 Final Project

Team submission for the OpenPencil project by Kai Janowicz and Danil Zanozin.

## Presentation and demo

- `COMP 590 OpenPencil.pdf` is the presentation.
- `COMP 590 OpenPencil.pptx` is the editable slide deck.
- `OpenPencil Ruler Guides Demo.mp4` demonstrates the feature in the production web build.

## Build and CI evidence

- `recordings/FT1.cast` records Kai's build and run.
- `recordings/FT3.cast` records the Ansible setup.
- `recordings/FT3P2.cast` records the Gitea and pull request workflow.
- `evidence/` contains the Gitea pull request, check, and editor screenshots.
- `ruler-guide-ci.yaml` is the Gitea workflow for the feature branch.

## Source

`open-pencil/` points to the `feat/ruler-guide-visibility` branch of the team's OpenPencil fork. The branch contains the ruler guide visibility feature and the Gitea workflow. The Ansible playbook builds this branch. `ruler-guide-visibility.patch` is the mail-formatted feature patch.

The feature addresses the visibility portion of [OpenPencil issue #2282](https://github.com/open-pencil/open-pencil/issues/2282). The assignment also requires a software release containing the feature and a pull request for grading the `FinalProject` folder.
