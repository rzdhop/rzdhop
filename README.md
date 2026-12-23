┌──(rzdhop㉿github)-[~]
└─$ neofetch
             .---.            rzdhop@github
           .'_:___".          Reverse Engineer & Kernel dev
           |__ --==|          Skills: C(++), ASM, Python, Linux Kernel, Windows Internals
           [  ]  :[|          Tools: IDA, Ghidra, WinDbg, YARA
           |__| I=[|          Blog: https://vrdu.notion.site/rekw-part-1
           / / ____|          Motto: "Learn hard, BSOD hard"
          |-/.____.'          Dev @ Adversium | ex MS-SIS @ ESIEA, Veolia, CERT TotalEnergies
         /___\ /___\

┌──(rzdhop㉿github)-[~]
└─$ cd projects && ls -l
drwxr-xr-x  1 rida  cybersec  4096 Dec 20 15:20  📁 Mini-Artex/
drwxr-xr-x  1 rida  cybersec  4096 Aug 13 17:33  📁 Erebos-Zero/
drwxr-xr-x  1 rida  cybersec  4096 May  7 14:58  📁 ClandestineCore/
drwxr-xr-x  1 rida  cybersec  4096 May  7 14:58  📁 SSDTEnum/
drwxr-xr-x  1 rida  cybersec  4096 May  7 14:58  📁 Enumerator/
drwxr-xr-x  1 rida  cybersec  4096 May  7 14:58  📁 REKW_Part1/
drwxr-xr-x  1 rida  cybersec  4096 Dec 23 14:58  🔜 future_projects.elf

┌──(rzdhop㉿github)-[~/projects]
└─$ cat Mini-Artex/README.md
🤖 Mini-Artex — Pentest web multi-agents (Python)

Objectif : refaire Artex en un seul notebook lisible, pour comprendre comment ça tient debout
   - Orchestrator : découpe l'objectif en 2 à 4 sous-objectifs
   - Planner      : relit le graphe, ajoute des étapes ou ferme l'objectif
   - Workers      : envoient les requêtes HTTP, notent les faits et les findings

Méthodo :
   - Contexte partagé dans un graphe (SQLite in-memory)
   - Un finding doit citer une ligne exacte de la réponse, sinon il est jeté
   - C'est du code qui décide de l'arrêt, pas un LLM (budget appels / tokens / temps)
   - La réponse de la cible est marquée untrusted (prompt injection)

Résultat : une SQLi trouvée et confirmée sur une app de lab, 69 appels LLM en 106 s

⚠️ Projet pour apprendre, pas un scanner

┌──(rzdhop㉿github)-[~/projects]
└─$ cat Erebos-Zero/README.md
🌑 Erebos-Zero — Mon arsenal perso de maldev (Windows x64)

Objectif : réécrire chaque technique à la main pour vraiment la comprendre
   - Loaders  : APC EarlyBird, Early Cascade, function stomping, mapping, thread hijacking
   - Bypasses : syscalls directs / indirects, Halo's Gate, stack spoofing, AMSI, KASLR
   - Misc     : PPID spoofing, IAT hiding, sleep masking (Ekko), PE parser

C2 maison (implant en C + ASM, serveur en Python) :
   - V.1 → beacon modulaire simple
   - V.2 → syscalls indirects + call stack spoofing + sleep masking + PE loader
   - V.3 → en cours

Plus de 10 000 lignes de C, C++, ASM et Python.

⚠️ Recherche et éducation uniquement

┌──(rzdhop㉿github)-[~/projects]
└─$ cat ClandestineCore/README.md
🔐 ClandestineCore — Rootkit kernel modulaire (Linux x86_64)

Hook sur do_send_sig_info via kprobe
   ↳ Intercepte les appels kill(pid, sig) au niveau noyau
   ↳ Chaque signal déclenche un handler spécifique (kSIGxxx)

Signaux spéciaux :
   - 51 (SIGALWRECV) → Enregistre un misc device /dev/devcc
   - 52 (SIGREMRECV) → Supprime le device
   - 53 (SIGHIDEMOD) → Cache le module (list_del(&THIS_MODULE->list))
   - 54 (SIGUNHIDEM) → Remet le module (list_add(...))
   - 55 (SIGSENDNET) → Envoie un payload TCP via kernel_sendmsg

Kernel-level stealth & full custom syscall hooking.

TODO: payload send via RAW packets

┌──(rzdhop㉿github)-[~/projects]
└─$ cat SSDTEnum/README.md
🧾 SSDTEnum — Énumération de la SSDT sous Windows 11 (x64)

Objectif : retrouver dynamiquement KeServiceDescriptorTable
   - Utilise LSTAR (MSR 0xC0000082) pour récupérer *KiSystemCall64
   - Analyse le flux jusqu’au lea r10, [KiServiceTable]
   - Résout les offsets vers les fonctions système

Driver kernel en C :
   - Dump l’index, offset et adresse de chaque entrée SSDT
   - Utilise DbgPrint pour afficher les infos depuis le kernel

Compile avec WDK, map avec kdmapper pour éviter la signature.

┌──(rzdhop㉿github)-[~/projects]
└─$ cat Enumerator/README.md
🧬 Enumerator — Kernel-mode Windows callback extractor

Objectif :
   - Enumérer dynamiquement les callbacks noyaux non exportés :
     • Processus (PsSetCreateProcessNotifyRoutine)
     • Threads (PsSetCreateThreadNotifyRoutine)
     • Chargement d’image (PsSetLoadImageNotifyRoutine)
     • Registre (CmRegisterCallback)

Méthodo :
   - Résolution dynamique via MmGetSystemRoutineAddress()
   - Reverse flow vers fonctions internes Psp*/Cmp*
   - Parsage brut de structures internes et listes chainées
   - Dump des pointeurs de fonction de callback (CALLBACK +0x8)

Communication :
   - IOCTL driver ↔ userland via interface buffered I/O
   - Client Windows (C++) envoie des commandes :
       → IOCTL_ENUM_PROC_CB / IOCTL_ENUM_THRD_CB / IOCTL_ENUM_LIMG_CB / IOCTL_ENUM_CMRG_CB
       → Affichage CLI des adresses de callback

⚠️ Utilisation prévue avec kdmapper (no DriverEntry STD)

Client : Menu terminal pour les envois d'IOCTL 
Driver : Là où toute la logique opère

┌──(rzdhop㉿github)-[~/projects]
└─$ watch ./future_projects.elf
[+] Blog    : le monde virtuel du kernel Windows (VBS, VTL0/VTL1, EPT à la main)
[+] Defense : piéger les agents IA qui attaquent (honeypot, tarpit, deception)
[+] C2      : Erebos V.3
to be continued...
