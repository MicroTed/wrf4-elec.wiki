18 Dec. 2023: 
  - Updated 4.3.1 and 4.5.1 to remove a couple arrays that were used without being defined (electricity only). 
  - Removed test code from noninductive charging option (nssl_isaund) 13 that caused spurious charge separation with no liquid water.
  - Also added support in 4.5.1 to reset lightning arrays correctly if history times are not exact multiples of the history frequency (which can happen with variable time step or dt that doesn't divide exactly).