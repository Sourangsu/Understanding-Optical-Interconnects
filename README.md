# Understanding Optical Interconnects

These Jupyter notebooks accompany the *Understanding Optical Interconnects* article series. They explore how a transmitter modulates light to carry data and how a receiver recovers the original bits.

The starting point is a simple end-to-end PAM4 link. The other notebooks take a closer look at individual stages, from how the electrical channel distorts a waveform to how the driver interfaces with an optical device. We then examine how four electrical input levels translate into optical power using a Mach–Zehnder modulator or a directly modulated vertical-cavity surface-emitting laser (VCSEL).

## Start with a message

[**Send your own message through a PAM4 optical link**](OpticalLink/PAM4_Optical_Link.ipynb)

Type a short message and follow it from bits to driver voltage, optical power, photodiode current and back to text. The animation builds the eye diagram from the received waveform as the message arrives.

<p align="center">
  <a href="OpticalLink/PAM4_Optical_Link.ipynb">
    <img src="OpticalLink/outputs/PAM4_Optical_Link.gif" alt="A simulated optical link showing the transmitted optical power, the receiver eye and the decoded message">
  </a>
</p>

This is the **starting model** for the series. It uses four-level pulse amplitude modulation (PAM4) at 50 Gbaud, or 100 Gb/s before overhead. Each symbol carries two bits and lasts just **20 ps**.

For a first pass, I start with four ideal voltage levels, give the driver and receiver a simple bandwidth limit, and represent the optical path by loss and delay. The receiver knows when to sample and learns its decision thresholds from a training sequence.

## Look more closely at each block

The individual notebooks explore assumptions that the starting model makes. Each runs independently, so you can follow the article series in order or start with the part of the link that interests you.

| Study | What the starting model assumes | What the study investigates |
| --- | --- | --- |
| [SerDes and the electrical channel](SerDes/SerDes_and_Electrical_Channel.ipynb) | The intended voltage levels are already available at the driver input. | How much of the previous symbol is still present when the next one arrives? How do channel loss, noise and equalization affect the receiver’s decisions? |
| [Drivers and the electrical-to-optical interface](Driver/Drivers_and_Electrical_to_Optical_Interface.ipynb) | The drive voltages and Mach–Zehnder modulator bias are already chosen. | How do the voltages at the electrical pins translate into optical power? Why can equally spaced voltages produce unevenly spaced optical levels? |
| [Optical transmitters, Part I — VCSELs](Transmitter/VCSEL/Vertical_Cavity_Surface_Emitting_Lasers.ipynb) | The Mach–Zehnder modulator receives 1 mW of continuous optical power. | How does a directly modulated VCSEL respond to a 50 Gbaud PAM4 signal? How does heating from neighboring lasers affect the current required to maintain all four optical levels? |

### One experiment that connects the notebooks

The Driver notebook asks where the optical power settles when a voltage is held constant. In the link notebook, the receiver samples 27/32 of the way through each 20 ps symbol, about **16.9 ps** after the symbol boundary. How much does the previous symbol still influence that sample?

In Section 6 of the link notebook, I reduce the driver and receiver bandwidths from 40 GHz to 12 GHz. The four drive voltages, modulator bias and optical path loss stay the same. Compare the [static transfer curve](OpticalLink/outputs/mzm_transfer.png) with the [two receiver eye diagrams](OpticalLink/outputs/receiver_eye_comparison.png). The static curve is unchanged, yet the eye openings shrink as successive symbols interfere.

We can examine a similar question in Section 6 of the VCSEL notebook. Consider [two identical transitions](Transmitter/VCSEL/outputs/figures/vcsel_pam4_history.png) from Level 0 to Level 3 at a bias current of 5 mA. Depending on the preceding symbols, the optical power after 20 ps is approximately 2.43 mW in one case and 1.92 mW in the other. Both would eventually settle at 2.75 mW if we held the current constant. How much of the previous signaling history does the laser retain?

As the series grows, I’ll keep this simple link as a reference. For each new block, I want to send the same message again, change one assumption and see whether it changes a decision at the receiver.

## Run locally

From the root of a downloaded or cloned copy of this repository, run the following commands in your Python environment.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open a notebook and select **Kernel → Restart Kernel and Run All Cells**. Each notebook writes to `outputs/` in its working directory. Run each from its own folder to keep results separate.

For the PAM4 link, type a line of text at **Message to send** and press Enter. Compare the transmitted and recovered text in Section 4, the eye diagrams in Section 6 and the animation in Section 8.

<details>
<summary>Run options and exported files</summary>

- Set `RUN_ANIMATION = False` in the first cell to skip media export. For unattended runs, set the `OPTICAL_LINK_MESSAGE` environment variable before launching Jupyter.
- After Section 4, run `simulate_link({"message": "Another test"})["metrics"]` in a new cell to try another message without writing files.
- The optical link exports [waveforms](OpticalLink/outputs/payload_waveforms.png), [model results](OpticalLink/outputs/model_results.json), a [GIF](OpticalLink/outputs/PAM4_Optical_Link.gif) and a [poster](OpticalLink/outputs/PAM4_Optical_Link_Poster.png). For [MP4 export](OpticalLink/outputs/PAM4_Optical_Link.mp4), install FFmpeg with libx264 support and add it to your PATH.
- The message is encoded as UTF-8. Font availability affects which characters appear in the animation. Your message is saved in the notebook outputs and exported files, so check them before sharing.
- The SerDes, Driver and VCSEL notebooks export figures, CSV tables, run summaries and package versions. Numba is optional for the SerDes equalizer.

</details>

## Interpreting the results

The parameters are illustrative. The animated eye uses only your message, while the bandwidth comparison uses a separate sequence of 4,096 PAM4 symbols. Even if all 8,192 test bits are recovered correctly, that short run cannot establish the bit error rate of a physical link.

The VCSEL notebook uses a hypothetical device to examine the relationships between bias current, optical power, modulation response and temperature. Its simulated optical eyes are evaluated at the laser output, before fiber coupling and photodetection. Applying the model to a particular device would require experimental characterization and validation.

[MIT License](LICENSE)
