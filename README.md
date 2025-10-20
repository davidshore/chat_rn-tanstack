# React Native + TanStack Query + Notes Backend

Du ska bygga en **React Native-app** som hämtar och sparar anteckningar via din backend från föregående veckor.  
Du tränar på att använda **TanStack Query i React Native**, hämta data från en server och uppdatera den med mutationer.

---

## Mål

- Anropa en existerande backend från en React Native-app
- Hämta, lägga till och ta bort data med **TanStack Query**
- Göra om server functions till server routes i **TanStack Start**
- Förstå hur Query och Mutation fungerar i React Native
- Uppdatera UI:t automatiskt när datan ändras

---

## 📁 Skapa react native projekt

Skapa en ny React Native-app:

```bash
npx create-expo-app rn-notes
cd rn-notes
npm install @tanstack/react-query
```

---

## 🪄 Steg 1: Sätt upp QueryClientProvider

I `App.tsx`, lägg till en QueryClientProvider som omsluter hela appen.

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
const queryClient = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      {/_ Din Notes-komponent här _/}
    </QueryClientProvider>
  );
}
```

---

## 🧾 Steg 2: Gör om dina server functions till server routes

React native kan inte läsa från server functions i Tanstack. Så dessa måste skrivas om.

- Kopiera ditt tidigare notes-projekt i tanstack start.

- Läs på om server routes: [https://tanstack.com/start/latest/docs/framework/react/guide/server-routes](https://tanstack.com/start/latest/docs/framework/react/guide/server-routes)

- Gör om alla server functions till server routes.

## 🧾 Steg 3: Hämta notes med useQuery

Skapa en fil `src/api/notes.ts` där du hämtar dina anteckningar från backend.

```ts
export async function getNotes() {
  const res = await fetch("http://localhost:3000/notes");
  return res.json();
}
```

I din komponent:

```tsx
import { useQuery } from "@tanstack/react-query";
import { getNotes } from "./api/notes";

function NotesList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["notes"],
    queryFn: getNotes,
  });

  if (isLoading) return <Text>Loading...</Text>;
  if (error) return <Text>Error loading notes</Text>;

  return (
    <ScrollView>
      {data.map((note: any) => (
        <Text key={note.id}>{note.title}</Text>
      ))}
    </ScrollView>
  );
}
```

---

## ✏️ Steg 3: Lägg till ny note med useMutation

```ts
export async function addNote(note: { title: string }) {
  const res = await fetch("http://localhost:3000/notes", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(note),
  });
  return res.json();
}
```

I din komponent:

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { addNote } from "./api/notes";

function AddNote() {
  const [title, setTitle] = useState("");
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: addNote,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["notes"] });
      setTitle("");
    },
  });

  return (
    <View>
      <TextInput value={title} onChangeText={setTitle} placeholder="New note" />
      <Button title="Add" onPress={() => mutation.mutate({ title })} />
    </View>
  );
}
```

---

## 🗑️ Steg 4: Ta bort en note

```ts
export async function deleteNote(id: number) {
  await fetch(`http://localhost:3000/notes/${id}`, { method: "DELETE" });
}
```

I komponenten:

```tsx
import { deleteNote } from "./api/notes";

function NotesList() {
  const queryClient = useQueryClient();
  const deleteMutation = useMutation({
    mutationFn: deleteNote,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["notes"] }),
  });

  const { data } = useQuery({ queryKey: ["notes"], queryFn: getNotes });

  return (
    <ScrollView>
      {data.map((note: any) => (
        <View key={note.id}>
          <Text>{note.title}</Text>
          <Button
            title="Delete"
            onPress={() => deleteMutation.mutate(note.id)}
          />
        </View>
      ))}
    </ScrollView>
  );
}
```

---

## 🎨 Steg 5: Kombinera allt

Visa `NotesList` och `AddNote` i din `App.tsx` under QueryClientProvider.

```tsx
<QueryClientProvider client={queryClient}>
  <View style={{ padding: 20 }}>
    <AddNote />
    <NotesList />
  </View>
</QueryClientProvider>
```

---

Du har nu byggt en **fullständig React Native Notes App** som kommunicerar med din backend via **TanStack Query** 🎉
