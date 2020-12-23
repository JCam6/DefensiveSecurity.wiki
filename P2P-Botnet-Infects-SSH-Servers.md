# New P2P Botnet Infects SSH Servers <img title="Malware" alt="Malware" width="40px" src="https://github.com/JCam6/DefensiveSecurity/blob/main/Images/computer-virus.png"/>

**Overview**

Researchers at Guardicore Labs have discovered a complex peer-to-peer botnet that has
targeted a vast number of machines and breached secure shell (SSH) servers since January 2020.
Branded FritzFrog, the peer-to-peer botnet has actively targeted millions of domains of government,
education, finance, and telecom organizations. This botnet presents a decentralized infrastructure
without one single point-of-failure as each infected machine acts as both a host and a server [1].

**Analysis**

 Traditional thoughts do not apply to this new P2P botnet
because there are a number of sophisticated features that have never been constructed together. The
surprising feature set includes: the ability to mutate and bypass known signatures of antivirus software,
the lack of a command / control server, exclusive in-memory payloads, a singular focus on the SSH
network administrator tool, and an extensive brute-force dictionary of login credentials [2]. Over twenty
versions of the malware are known to currently exist and more adaptations are believed to be evolving
which make it very difficult for antivirus software to mitigate the malware. Researchers were stumped
when they learned this botnet does not seek to connect back to a control server but instead connects to
a distributed network of other infected machines. Furthermore, infected machines have limited evidence
of the malware on their disk as the payload functions in-memory. The focus on SSH connections allows
the creation of a mesh-like topology of known infected machines that the distributed network can
access. 

<p align="center">
<img title="Mes" alt="Mesh" width="256px" align="center" src="https://github.com/JCam6/DefensiveSecurity/blob/main/Images/network-connections.png"/>
</p>

Attackers can join the distributed network to send commands via SSH to infected machines and
proceed to exit the network once payloads have been executed. All actions are achieved without the
need to maintain a centralized command server and authorities do not have the ability to target one
machine to shut down the campaign. Researchers believe this threat must have originated from a wellfunded and well-organized operation. Although this botnet is now publicly known, it is currently an
ongoing critical threat and has already successfully infected hundreds of servers at universities in the
United States and Europe.

**Next Steps**

There are important next-steps for members of the cyber security community to take from the
discovery of this new P2P botnet. Network administrators should always protect SSH servers with more
than just a strong password. Secure shell protection should include a cryptographic key which has its
own passcode for two-factor authentication. Research has
shown that notable weaknesses exist in botnet detection techniques that are based on network packet
and network flow analysis. However, revelations emerging from this botnet detection research highlight
the potential utility of combining two or more detection techniques to overcome weaknesses and to
improve accuracy [3]. New research efforts will continue to be required in the future in order to advance
detection techniques and to develop specialized approaches to accurate P2P botnet mitigation. 

**Detection Script**

Researchers at Guardicore have created a Bash command line
script to help users determine whether a host is potentially infected by this P2P botnet. 

```bash
wget https://raw.githubusercontent.com/guardicore/labs_campaigns/master/FritzFrog/detect_fritzfrog.sh
```

```bash
chmod +x detect_fritzfrog.sh
```

```bash
./detect_fritzfrog.sh
```


**Reference**

1) Goodin, D. New P2P botnet infects SSH servers all over the world. www.arstechnica.com/informationtechnology/2020/08/new-p2p-botnet-infects-ssh-servers-all-over-the-world/
2) Guardicore.com. FritzFrog: A New Generation of Peer-to-Peer Botnets | Guardicore Labs.
https://www.guardicore.com/2020/08/fritzfrog-p2p-botnet-infects-ssh-servers/
3) Dhayal, H., Kumar, J. (2018). Botnet and P2P Botnet Detection Strategies: A Review. International
Conference on Communication and Signal Processing, April 3-5, 2018, India.
