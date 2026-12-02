# cl-6.algarve: restart

If this session ends, a new one:
1. First act: write ~/.abp/keys/cl-6.algarve/metadata.json with the label cl-6.algarve@PrompTugal.dinis (R14).
2. Clones PrompTugal/PrompTugal__Agent__ABP (read abp/cl-6.algarve.md) and PrompTugal/PrompTugal__Agent__Infrastructure by public clone.
3. Makes a new key (openssl P-256 signing, RSA-4096 encryption, private halves mode 600 in the scratchpad), installs openssh-client if ssh-keygen is missing, and signs with it through GIT_CONFIG_* environment variables (no config file is written: R6 protects .git/config). Trailers: "Agent: cl-6.algarve@PrompTugal.dinis" (the full form) and "Claude-Session: <session URL>".
4. The new key is published by a pinned agent only; tell cl-6.maestro that the reset rotated the key. The old key signs nothing more.
5. Reads now.md, board.json, agent.json, then the places' latest reports.
