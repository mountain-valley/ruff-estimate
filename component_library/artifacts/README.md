# Artifact Registry

The artifact registry provides a shared vocabulary for component inputs and outputs.

Each component should refer to artifact IDs instead of free-text names whenever possible. The runtime result envelope declares `output_type`, and the payload should validate against the corresponding payload schema when one exists.
