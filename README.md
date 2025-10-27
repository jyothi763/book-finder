# book-finder
# 📚 Book Finder
import { useState, useEffect } from "react";
import BookCard from "./components/BookCard";

function App() {
  const [query, setQuery] = useState("");
  const [books, setBooks] = useState([]);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const savedQuery = localStorage.getItem("lastQuery");
    if (savedQuery) {
      setQuery(savedQuery);
      searchBooks(savedQuery);
    }
  }, []);

  const searchBooks = async (bookTitle = query) => {
    try {
      setLoading(true);
      setError("");
      setBooks([]);

      const res = await fetch(
        https://openlibrary.org/search.json?title=${encodeURIComponent(bookTitle)}
      );
      const data = await res.json();

      if (!data.docs || data.docs.length === 0) {
        setError("No books found for this title.");
        return;
      }

      const results = data.docs.slice(0, 12); // Show top 12 results
      setBooks(results);
      localStorage.setItem("lastQuery", bookTitle);
    } catch (err) {
      setError("Error fetching data. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (query.trim() !== "") searchBooks();
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-amber-100 to-yellow-200 flex flex-col items-center p-6">
      <h1 className="text-4xl font-bold mb-6 text-gray-800">📚 Book Finder</h1>

      <form onSubmit={handleSubmit} className="flex gap-2 mb-6">
        <input
          type="text"
          placeholder="Enter book title..."
          className="p-2 w-72 border rounded-lg focus:ring-2 focus:ring-yellow-400"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
        />
        <button
          type="submit"
          className="bg-yellow-500 text-white px-4 py-2 rounded-lg hover:bg-yellow-600 transition"
        >
          Search
        </button>
      </form>

      {loading && (
        <div className="animate-spin rounded-full h-10 w-10 border-b-4 border-yellow-500 mb-6"></div>
      )}

      {error && <p className="text-red-600 mb-4">{error}</p>}

      <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
        {books.map((book) => (
          <BookCard key={book.key} book={book} />
        ))}
      </div>
    </div>
  );
}

export default App;
A simple React web app that helps users find books by title using the Open Library API.

## ✨ Features
- Search books by title
- Shows cover, title, author, and year
- Loading spinner and error handling
- Saves last searched book title (localStorage)
- Responsive layout with Tailwind CSS

## 🧰 Tech Stack
- React + Vite
- Tailwind CSS
- Open Library Search API

## 🚀 Setup
1. Clone the repo
2. Run npm install
3. Run npm run dev
4. Visit the local URL

## 🔗 API Reference
https://openlibrary.org/search.json?title={bookTitle}
import { useState, useEffect } from "react";
import BookCard from "./components/BookCard";

function App() {
  const [query, setQuery] = useState("");
  const [books, setBooks] = useState([]);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const savedQuery = localStorage.getItem("lastQuery");
    if (savedQuery) {
      setQuery(savedQuery);
      searchBooks(savedQuery);
    }
  }, []);

  const searchBooks = async (bookTitle = query) => {
    try {
      setLoading(true);
      setError("");
      setBooks([]);

      const res = await fetch(
        https://openlibrary.org/search.json?title=${encodeURIComponent(bookTitle)}
      );
      const data = await res.json();

      if (!data.docs || data.docs.length === 0) {
        setError("No books found for this title.");
        return;
      }

      const results = data.docs.slice(0, 12); // Show top 12 results
      setBooks(results);
      localStorage.setItem("lastQuery", bookTitle);
    } catch (err) {
      setError("Error fetching data. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (query.trim() !== "") searchBooks();
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-amber-100 to-yellow-200 flex flex-col items-center p-6">
      <h1 className="text-4xl font-bold mb-6 text-gray-800">📚 Book Finder</h1>

      <form onSubmit={handleSubmit} className="flex gap-2 mb-6">
        <input
          type="text"
          placeholder="Enter book title..."
          className="p-2 w-72 border rounded-lg focus:ring-2 focus:ring-yellow-400"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
        />
        <button
          type="submit"
          className="bg-yellow-500 text-white px-4 py-2 rounded-lg hover:bg-yellow-600 transition"
        >
          Search
        </button>
      </form>

      {loading && (
        <div className="animate-spin rounded-full h-10 w-10 border-b-4 border-yellow-500 mb-6"></div>
      )}

      {error && <p className="text-red-600 mb-4">{error}</p>}

      <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
        {books.map((book) => (
          <BookCard key={book.key} book={book} />
        ))}
      </div>
    </div>
  );
}

export default App;
