# Requirements: 

* We want multible people to be able to label data at the same time (from diferent devices)

-> we need a server with a gpu for our rl backend
-> we should use python for the backend as well as the rf part for easier integration
-> a framework like flask would be anb easy integration while fastapi gives us a more flexible 


# Where to host the backend?

## CIP:
* Rules for cip usage: https://www.rz.ifi.lmu.de/infos/rechenjobs_de.html
* For our use case Slurm has to be used (https://www.rz.ifi.lmu.de/infos/slurm_de.html https://slurm.schedmd.com/) 
* We need "abakus" server (with gpu) which has to be requested by mail

+ free
- difficult to implement (unclear how to implement the hf part / make it externaly accessable)


## normal pc
+ free
- possible bad performance


## Server rental
- expensive
+ full control of the system
+ easy setup for an accessable frontend

## Google collab
* https://research.google.com/colaboratory/faq.html
+ free to a certain degree
- have to use Jupyter Notebooks


