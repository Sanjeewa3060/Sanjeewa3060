![Nagendran Sanjeevan — Software Engineering and Machine Learning · Hatton, Sri Lanka](./highlands.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/nagendran-sanjeevan-1a910426a/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://medium.com/@nagendransanjeewa3060"><strong>Technical writing</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Sanjeewa3060?tab=repositories"><strong>All repositories</strong></a>
</p>

I’m **Nagendran Sanjeevan**, a software developer from Hatton, Sri Lanka. I build Python APIs and React applications, with a focus on computer vision and multilingual document processing.

I’m a **Product Strategy & Development Intern at Techloom.ai** and a final-year **BICT (Hons)** student at the **University of Vavuniya**.

## Current work

At Techloom.ai, I test and debug workflows across the KAIONEX finance, employee management, and point-of-sale applications. I also review sign-in flows, role-based permissions, and database backups.

### [KAIONEX OCR Engine](https://github.com/Sanjeewa3060/kaionex-ocr-engine)

I’m building an API that turns Sri Lankan receipts and bus tickets into expense records. One challenge is reading handwritten Tamil alongside printed Sinhala and English. Another is handling uploads when a phone loses its connection.

If a client retries an upload with the same request key but a different document, the API returns a conflict. That prevents the app from showing the first document’s result for the second upload.

`Python` `FastAPI` `PyTorch` `Supabase` · [API entry point](https://github.com/Sanjeewa3060/kaionex-ocr-engine/blob/main/app/main.py) · [Smoke test](https://github.com/Sanjeewa3060/kaionex-ocr-engine/blob/main/scripts/run_local_smoke_test.py)

<details>
<summary><strong>See the animated ticket example</strong></summary>

![A sample Hatton to Kandy ticket becomes a transport expense of LKR 250](./receipt-demo.svg)

This illustration uses a fictional fare to show the intended workflow.

</details>

## Selected projects

### [University Event Approval & Venue Management](https://github.com/Sanjeewa3060/university-event-approval-system)

Student clubs can book a venue separately from submitting an event proposal. The booking check blocks requests that overlap an approved reservation while allowing one event to start as another ends.

`Node.js` `Sequelize` `SQLite` `MySQL` · [Booking logic](https://github.com/Sanjeewa3060/university-event-approval-system/blob/main/backend/routes/venueRoutes.js)

### [LeafGuard AI](https://github.com/Sanjeewa3060/Potato-Disease-Classification)

A potato leaf classifier that distinguishes early blight, late blight, and healthy leaves. The prediction endpoint returns a probability for each class so the interface can show how close the alternatives were.

`Python` `TensorFlow` `FastAPI` · [Prediction endpoint](https://github.com/Sanjeewa3060/Potato-Disease-Classification/blob/main/potato-disease-classification-main/api/main.py)

### [VitalAI](https://github.com/Sanjeewa3060/VitalAI)

An educational health tracker that combines a weekly planner with a Random Forest classifier. The training script generates synthetic records so developers can run the example locally without patient data.

`Flask` `scikit-learn` `SQLite` · [Training script](https://github.com/Sanjeewa3060/VitalAI/blob/main/train_model.py)

## Technical skills

**Core stack** · Python, TypeScript, React, FastAPI, PostgreSQL, PyTorch

<details>
<summary>Additional languages, frameworks, and tools</summary>

| Area | Technologies |
| --- | --- |
| Languages | JavaScript, SQL, Java, C++, C# |
| Web and mobile | React Native, Flutter, HTML, CSS, Tailwind CSS |
| Backend and data | Node.js, Flask, Django, MySQL, SQLite, Supabase |
| Machine learning | TensorFlow, scikit-learn |
| Development | Git, GitHub, Docker, pytest, VS Code, Figma |

</details>

## Community leadership

At the **University of Vavuniya**, my roles have included chairperson of the Mozilla Campus Club, vice chair of the IEEE Computer Society, and event coordinator for TechMeetup. I’ve also served as vice president of the **ZeroPlastic Vavuniya Community**.

---

I’m open to software engineering opportunities and collaborations on multilingual OCR. [Get in touch on LinkedIn](https://www.linkedin.com/in/nagendran-sanjeevan-1a910426a/).
