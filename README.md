# MedLink

Telehealth and medical supply platform. Patients book and chat with doctors, and medical suppliers list and sell products.

University final-year project, built by a team.

## Features

**Telehealth**

- Find doctors, book appointments and set availability
- Live chat between patients and doctors
- Prescriptions, ratings and payments
- Health assistant that answers questions from uploaded documents, with Amharic support

**Medical supplies**

- Product listings, orders and ratings
- Separate dashboards for each role
- Admin area for reviewing users

The interface has English, Amharic and Tigrinya translations.

## Built with

| Part | Tools |
| --- | --- |
| Frontend | Next.js 15, React 19, Tailwind CSS, Apollo Client |
| Backend | Node.js, Express, GraphQL, Socket.IO |
| Data and login | Firebase |
| Payments | Chapa |
| Assistant | LangChain, FAISS |

## Run it locally

Install and start each part in its own terminal:

```bash
cd backend && npm install && npm run dev
```

```bash
cd frontend && npm install && npm run dev
```

You need your own Firebase project and keys. Set `CHAPA_SECRET_KEY` and `OPENROUTER_API_KEY` in `backend/.env`, and the `NEXT_PUBLIC_*` values in `frontend/.env.local`.
