# Bayesian network lab: will I make my appointment?

Lab 4 for the Artificial Intelligence course (CS3081) at Effat University, 2026.

A small Bayesian network models a trip to an appointment: **rain** affects **track maintenance**, both affect whether the **train** is on time or delayed, and the train decides whether I **attend or miss** the appointment.

In `bn_lab.ipynb` I:

- Build the network and its probability tables with [pgmpy](https://pgmpy.org/).
- Compute joint probabilities by hand, for example no rain, no maintenance, train on time.
- Run exact inference with Variable Elimination, such as "given I missed the appointment, how likely was heavy rain?"
- Check that pgmpy's answer (0.4601) matches my hand calculation, and explain why in the short answers.

![Lab output](lab_output.png)

## Run it

```
pip install -r requirements.txt
jupyter notebook bn_lab.ipynb
```

Or open the notebook in Google Colab.

---

More of my work: [rawadosabi.github.io](https://rawadosabi.github.io)
