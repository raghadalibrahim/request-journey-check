# Security policy

The imported form has no authentication configured. Enable Basic Auth, use HTTPS and restrict access to the intended client before sharing. Keep credentials in n8n.

The 4 MiB rule runs after the upload reaches n8n. Set request limits at the hosting layer and allow for multiple files and form overhead. Review binary storage, retention and access policies. Use test data in demonstrations.

Treat all uploads as untrusted. Header checks cannot establish file safety. Apply your usual malware scanning and document handling procedures before opening files.

Report issues privately to the repository owner with redacted details. Never attach client files to public issues.
