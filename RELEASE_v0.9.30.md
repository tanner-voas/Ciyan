# 0.9.30 — Shared Azure speech credentials

Azure Speech key and region are now configured in the shared Google Drive secret vault. Existing locally encrypted credentials may be migrated explicitly using their original unlock code; an existing shared key is not overwritten by migration. Voice and playback preferences remain Ciyan-specific. Existing backup compatibility is retained. Old backups may still contain their original encrypted credentials.
