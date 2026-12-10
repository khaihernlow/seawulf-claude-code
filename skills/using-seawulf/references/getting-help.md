# Getting help from RCI (support tickets)

**Claude drafts tickets; the user submits them.** A ticket goes to people under the user's name, so never
submit one or log in to the helpdesk. Hand the user a ready-to-paste draft and the link.

- Helpdesk: https://iacs.supportsystem.com/ (web form; RCI lists no support email)

## The form (as of 2026-12-05)

The user fills in **Name**, **Email**, **Phone** (optional) and **Net ID** themselves, so leave them out of the
draft. Then:

- **Help Topic**, a dropdown with exactly these choices: Access Issue · Feedback · General Inquiry · Report a
  Problem · Request a Project Number · Request a Project Number - NVwulf · Request a Project Number(Ookami) ·
  Request access to Gaussian (G16) software · Request an Account for NVwulf · Request an Account for Ookami ·
  Request an Account for SeaWulf · Request RPX CIFS Share(RPX Only) · Request Shared Storage · Software
  install requests. Questions and advice → **General Inquiry**; something broken (failed jobs, blocks, slow
  transfers) → **Report a Problem**.
- Choosing a topic shows **Issue Summary** (a short one-line box: keep it under ~50 characters, e.g. "Large
  model downloads on NVwulf") and a rich-text **Details** box, plus attachments and a CAPTCHA.
- Write Details as **plain paragraphs**: no hard line breaks inside a paragraph, no markdown, no code-block
  formatting. Text pasted with wrapped lines comes out ragged in the editor. Ask the questions in sentences
  rather than a numbered list.
- For faster, informal help: RCI's virtual office hours (times on rci.stonybrook.edu's Events page)

## When a ticket is the right step

Check the references and RCI's docs first, then open a ticket for:
- a block only RCI can lift (e.g. NVwulf's `reducequotablock-qos` staying after the user is back under quota);
- accounts and access ("Request an account for SeaWulf", "Request an Account for NVwulf"; new projects are faculty-only);
- storage requests (project space, more quota);
- jobs that keep failing for no reason the user can find, `NODE_FAIL` on the same node repeatedly, modules that won't load on a node type, transfers that fail or crawl;
- advice on submitting jobs, managing storage or setting up software.

Not for: queue waits explained by load or down nodes (show the user `squeue`/`sinfo`), or anything this skill
already answers.

## What every ticket needs (RCI's list, plus what makes it actionable)

1. **Cluster** (SeaWulf or NVwulf) and **login node**
2. **Queue and node type** used
3. **Job ID(s)** and the **job script path**
4. **Exact commands** run
5. **Error messages or log output**: the relevant lines, not whole logs
6. **What was already tried**
7. For account or storage issues: **NetID, PI, project number** (and the Slurm account and QOS names if relevant)

Gather the facts first with commands, not from memory: `sacct -j <id> --format=JobID,State,ExitCode,Elapsed,NodeList`,
`sacctmgr -n -P show assoc user=$USER format=Account,QOS`, quota (`myquota` on SeaWulf,
`du -sh /lustre/nvwulf/home/$USER` on NVwulf).

## Draft format

Show the user the help topic, the issue summary and the details, plainly. In chat, put the summary and the details
each in its own code block so they copy cleanly, with the details as unwrapped paragraphs:

Help topic: **Report a Problem**

Issue summary:
```
NVwulf jobs still blocked after getting under quota
```

Details:
```
Hi,

I'm on NVwulf (Slurm account <account>). Every job I submit pends with QOSMaxJobsPerUserLimit, and my association is on reducequotablock-qos. My home directory was over its 20 GB quota (27.4 GB), but since <date/time> it's at 1.2 GB (du -sh /lustre/nvwulf/home/$USER). For example, job <id> (debug-b40x4, 1 GPU) is still pending with QOSMaxJobsPerUserLimit.

Could you lift the block, or tell me when it clears automatically?

Thanks,
<name>
```

Keep it short and factual: one problem per ticket, no guesses stated as facts, no passwords or tokens.
