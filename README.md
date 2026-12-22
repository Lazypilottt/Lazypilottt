### Hi, I'm Aditya Yadav

**Portfolio:** [lazypilottt.github.io/adityayadav](https://lazypilottt.github.io/adityayadav/)

Computer Science at **IIT Bhilai**. I build security and systems tooling: a post-quantum cryptography test bench in Rust, a firewall for AI agents, and microVM sandboxes in Go. I also work on applied ML research in adversarial attacks and cross-modal retrieval.

**Looking for:** software engineering roles in systems, security, or ML infrastructure.<br>
**Currently:** adding cross-library differential fuzzing to [Latticeproof](https://github.com/Lazypilottt/Latticeproof).

[LinkedIn](https://linkedin.com/in/aditya-yadav-x) · [X](https://x.com/Lazypilottt) · [Email](mailto:adityay@iitbhilai.ac.in)

---

#### Featured

**[Latticeproof](https://github.com/Lazypilottt/Latticeproof)**: post-quantum cryptography test bench · *Rust*<br>
My from-scratch implementations of ML-KEM (FIPS 203) and ML-DSA (FIPS 204) act as a reference oracle (`no_std`, no `unsafe`). The oracle passes all 7,321 NIST ACVP, C2SP CCTV and Wycheproof test vectors. Latticeproof runs OpenSSL, AWS-LC, liboqs, Go, CIRCL and RustCrypto through the same checks and compares their output with the oracle's, byte for byte. When outputs disagree, it reports the first FIPS algorithm step where they diverge. It also includes a cross-library interoperability grid, a constant-time lab, and fuzzing.

**[Airlock](https://github.com/Lazypilottt/Airlock)**: firewall for AI agents that use MCP tools · *Python*<br>
Airlock sits between an MCP client (Cursor, VS Code, Windsurf) and its tool servers. It catches prompt injection in tool results, secret or untrusted data leaving through tool calls, planted honeytokens, and poisoned or rug-pulled tool definitions. It blocks 8 of 8 red-team scenarios. On the InjecAgent benchmark, it flags all 1,054 override-style injections and stops all 1,088 data-exfiltration attempts, adding 14 ms at the median.

**[Forkbox](https://github.com/Lazypilottt/forkbox)**: self-hostable Firecracker sandboxes that fork · *Go*<br>
A sandbox runtime for AI agents. Forkbox turns one running microVM into N copy-on-write children, so an agent can try several approaches in parallel and keep the one that works. It also supports checkpoint and rewind, and serves memory pages over userfaultfd. Agents drive it through a gRPC daemon, a Python SDK, or an MCP server. A new sandbox runs its first command in about 100 ms (median).

**[s3f](https://github.com/Lazypilottt/s3f)**: fast S3 client and CLI · *Rust, with Python and Node bindings*<br>
s3f skips the AWS SDK and signs SigV4 requests itself. It lists key ranges in parallel and streams multipart uploads and ranged downloads. In local MinIO benchmarks it was faster than s5cmd, mc and the AWS CLI at uploading, downloading and listing. It used 17–22 MB of memory, against 154–412 MB for the AWS CLI.

**[DiffAM, extended](https://github.com/Lazypilottt/DiffAM-Driven-Adversarial-Makeup-Transfer-and-Face-Recognition-Robustness)**: adversarial makeup against face recognition · *PyTorch*<br>
I reproduced DiffAM (CVPR 2024) on a single T4 GPU and added a similarity-guided attack budget: how close a face's nearest look-alike is in a 47,009-face ArcFace gallery decides how hard the attack pushes. I also documented two pitfalls in the upstream code that silently switch off parts of the method.

**[Poise](https://github.com/Lazypilottt/poise)**: mock-interview coach · *Django, Praat, MediaPipe*<br>
Poise scores your pace, fluency, clarity, vocal expression and posture from a webcam recording, and tracks your progress across sessions. Analysis runs on your own server with no paid APIs, and each recording is deleted as soon as it has been analysed.

#### More projects

- **[Nodes & Nations](https://github.com/Lazypilottt/Nodes_And_Nations)**: analyses the global migration network and forecasts where people displaced by a crisis will go; back-tested on seven real crises. *Python, TypeScript*
- **[Moodify](https://github.com/Aj1359/Moodify)**: suggests songs from how you say you feel, in English, Hindi or Hinglish. A team project where I wrote most of the commits. *React Native, Node.js, Supabase, Gemini*
- **[JalaSetu](https://github.com/Lazypilottt/Jalasetu)**: finds farm-pond sites and their catchments from elevation data. *FastAPI, React, Leaflet*
- **[ScoreCliff](https://github.com/Lazypilottt/scorecliff)**: hard-negative mining for CLIP text-to-image retrieval on MS-COCO. *PyTorch, OpenCLIP*
- **[ReverseGPT](https://github.com/Lazypilottt/ReverseGPT)**: GitHub issue triage in plain English, planned as chained API calls and shown as a dry run before anything changes. *Python, LLMs*
- **[ChatFat](https://github.com/Lazypilottt/Chatfat-Messaging)**: group chat on raw WebSockets, with end-to-end encrypted rooms. *Node.js, PostgreSQL*

#### Stack

**Languages:** Rust, Go, Python, TypeScript/JavaScript, C/C++<br>
**Systems and security:** Firecracker/KVM, gRPC, Docker, cargo-fuzz, Valgrind, GitHub Actions, S3<br>
**ML:** PyTorch, OpenCLIP, InsightFace, MediaPipe, ONNX<br>
**Web:** React, React Native, Node.js, Django, FastAPI, PostgreSQL, MongoDB
