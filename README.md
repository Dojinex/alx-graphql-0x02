# Query the GraphQL Endpoint

## 📌 Project Overview

This project focuses on **querying a GraphQL endpoint from a React (Next.js) application**. Using the **Rick and Morty GraphQL API**, the application fetches and displays episode data with pagination support. Apollo Client is used to manage GraphQL queries and state, while TypeScript ensures strong typing across the app.

This task is part of the **ALX GraphQL curriculum** and builds on the previous setup by introducing **typed queries, interfaces, and UI components**.

---

## 🎯 Objectives

* Learn how to query a GraphQL endpoint using Apollo Client
* Fetch episode data from the Rick and Morty GraphQL API
* Use TypeScript interfaces to type GraphQL responses
* Implement pagination with GraphQL variables
* Create reusable UI components for displaying data

---

## 🛠️ Technologies Used

* **Next.js**
* **React**
* **TypeScript**
* **Apollo Client**
* **GraphQL**
* **Tailwind CSS**

---

## 📁 Project Structure

```
alx-rick-and-morty-app/
├── components/
│   └── common/
│       └── EpisodeCard.tsx
├── graphql/
│   ├── apolloClient.ts
│   └── queries.ts
├── interfaces/
│   └── index.ts
├── pages/
│   ├── _app.tsx
│   └── index.tsx
├── styles/
│   └── globals.css
├── README.md
└── package.json
```

---

## ⚙️ Setup Instructions

### 1️⃣ Duplicate the Previous Project

```bash
cp -r alx-graphql-0x01 alx-graphql-0x02
```

### 2️⃣ Navigate to the App Directory

```bash
cd alx-graphql-0x02/alx-rick-and-morty-app
```

---

## 🧩 TypeScript Interfaces

### 📄 `interfaces/index.ts`

```ts
interface InfoProps {
  pages: number;
  next: number;
  prev: number;
  count: number;
}

export interface EpisodeProps {
  id: number;
  name: string;
  air_date: string;
  episode: string;
  info: InfoProps;
}

export type EpisodeCardProps = Pick<
  EpisodeProps,
  "id" | "name" | "air_date" | "episode"
>;
```

These interfaces define the structure of the GraphQL response and component props.

---

## 🖥️ Querying the GraphQL Endpoint

### 📄 `pages/index.tsx`

```ts
import { useQuery } from "@apollo/client";
import { GET_EPISODES } from "@/graphql/queries";
import { EpisodeProps } from "@/interfaces";
import EpisodeCard from "@/components/common/EpisodeCard";
import { useEffect, useState } from "react";

const Home: React.FC = () => {
  const [page, setPage] = useState<number>(1);

  const { loading, error, data, refetch } = useQuery(GET_EPISODES, {
    variables: { page },
  });

  useEffect(() => {
    refetch();
  }, [page, refetch]);

  if (loading) return <h1>Loading...</h1>;
  if (error) return <h1>Error</h1>;

  const results = data?.episodes.results;
  const info = data?.episodes.info;

  return (
    <div className="min-h-screen flex flex-col">
      <main className="flex-grow p-6">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {results &&
            results.map(({ id, name, air_date, episode }: EpisodeProps) => (
              <EpisodeCard
                key={id}
                id={id}
                name={name}
                air_date={air_date}
                episode={episode}
              />
            ))}
        </div>

        <div className="flex justify-between mt-6">
          <button onClick={() => setPage((p) => (p > 1 ? p - 1 : 1))}>
            Previous
          </button>
          <button
            onClick={() => setPage((p) => (info && p < info.pages ? p + 1 : p))}
          >
            Next
          </button>
        </div>
      </main>
    </div>
  );
};

export default Home;
```

---

## 🧱 Episode Card Component

### 📄 `components/common/EpisodeCard.tsx`

```ts
import { EpisodeCardProps } from "@/interfaces";

const EpisodeCard = ({ id, name, air_date, episode }: EpisodeCardProps) => {
  return (
    <div
      key={id}
      className="bg-white cursor-pointer shadow-md rounded-lg p-4 m-4"
    >
      <div className="flex justify-between items-center">
        <h2 className="text-xl font-semibold text-gray-800">{name}</h2>
        <span className="border px-2 text-xs rounded-full bg-blue-600 text-white">
          {episode}
        </span>
      </div>
      <p className="text-gray-600">{air_date}</p>
    </div>
  );
};

export default EpisodeCard;
```

---

## ▶️ Running the Application

```bash
npm run dev
```

Visit in your browser:

```
http://localhost:3000
```

You should see a paginated list of Rick and Morty episodes rendered from the GraphQL API.

---

## ✅ Expected Outcome

* Episodes are fetched from the GraphQL endpoint
* Pagination works using GraphQL variables
* TypeScript enforces correct data usage
* UI components display episode data correctly

---

## 📌 Repository Information

* **GitHub Repository:** `alx-graphql-0x02`
* **Directory:** `alx-rick-and-morty-app`
* **Mandatory Files:**

  * `README.md`
  * `interfaces/index.ts`
  * `pages/index.tsx`
  * `components/common/EpisodeCard.tsx`


