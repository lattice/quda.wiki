# Developer call 2015-05-28

0. Follow up from previous call (May 7th)


1. Development updates - part I
   * issues
       *  all open: https://github.com/lattice/quda/issues?q=is%3Aopen+is%3Aissue
       *  updated since last call: https://github.com/lattice/quda/issues?utf8=✓&q=is%3Aissue+updated%3A%3E%3D2015-05-07
   * pull requests
        * open pull requests: https://github.com/lattice/quda/pulls
        * merged since last call: https://github.com/lattice/quda/pulls?utf8=✓&q=is%3Apr+closed%3A%3E%3D2015-05-07+
    * features which are being worked on
        * feature/contractions branch (AlexVaq)
            + performance issues, bilinear contraction code and tuning
            + interfaces for contractions, adding structures to quda.h
        * feature/dynamic_clover_invert branch (AlexVaq)
            + sense of dynamic inversion for clover fermions?
    * features which people want / plan to work on
        + interfaces for developing strictly on device, guidelines? (AlexVaq)
        + topological charge measure and reuse of Fmunu tensor from clover (AlexVaq)

2. quda 0.7.1 release plans


***
_Pending topics_
* Automated Testing
* Code style