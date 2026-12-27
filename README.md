# Four Intel NICs at once on Renku OS

A stress test of the Renku OS network stack with four emulated Intel NICs
(e1000, e1000e, igb, 82545EM) carrying traffic at the same time, and the TCP
`SO_REUSEADDR` bug it turned up (fix in review: RenkuOS/Source#2250).

Read it at https://idumych.github.io/renku-multi-nic/
