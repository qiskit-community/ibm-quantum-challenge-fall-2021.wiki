#### Why am I seeing "BrokenProcessPool" error in `prepare_ex4c`?
This is likely due to [memory issues](https://github.com/Qiskit/qiskit-terra/issues/5895) when creating the job with a large and complex circuit. We are investigating the issues further. In the mean time, you can try to [run the notebooks locally](https://github.com/qiskit-community/ibm-quantum-challenge-fall-2021/wiki#can-i-run-the-challenge-notebooks-on-a-local-computer) and [grade locally](https://github.com/qiskit-community/ibm-quantum-challenge-fall-2021/wiki#can-we-check-answers-on-a-local-computer).

#### Why am I seeing "Unable to obtain job URLs" error in `grade_ex4c`?
You can [follow the steps](https://qiskit.slack.com/archives/C02G3A2F1TR/p1635647261485000?thread_ts=1635643892.479600&cid=C02G3A2F1TR) mentioned by Yusheng Zhao in the challenge slack channel to resolve this issue. Alternatively, you can try re-run prepare_ex4c to submit another job and grade again.

#### Can I get more meaningful error messages than `Oops 😕! Your answer is incorrect`?
Yes, in fact we have implemented a few meaningful error messages but a bug has prevented the messages to come through when `grade_ex4c(job)` is run. Here's a work around:

```python
from qc_grader.grade import grade_job
grade_job(job, '4c')
```
However, `grade_job` only checks your answer, it does NOT submit your answer. To submit your answer, please use `grade_ex4c(job)`.

#### U1 formula in Challenge 4c -Step 1
The correct equation of U1 gate is; 
`U1(-gamma*(L2-L1))=exp^(-i(gamma*(L2-L1)))`
Also, be careful to use the appropriate sign in the phase of `U1`, when creating `phase_return` function.