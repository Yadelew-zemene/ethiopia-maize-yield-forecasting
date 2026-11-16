# Contribution guidelines

1. Read the README and relevant research protocol before changing data or methodology.
2. Use an Issue for each bounded task; record an owner and acceptance criteria.
3. Create a focused branch from an up-to-date `main`.
4. Keep raw data immutable. Put transformations in scripts/notebooks and processed outputs in `data/processed/`.
5. Cite and document every external data source, including access and publication dates.
6. Do not invent values, hide missingness, or use information unavailable at a historical forecast origin.
7. Run relevant tests and review notebook outputs before opening a PR.
8. Explain the research significance and evidence in the PR.
9. Request review from another member before merging.
10. Never commit secrets, access tokens, or restricted datasets.
