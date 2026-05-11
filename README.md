import { useState } from "react";

export default function AnimeAppTemplate() { const [user, setUser] = useState(null);

const handleLogin = () => { const fakeUser = { name: "Anime User", email: "user@xenotaku.com", };

setUser(fakeUser);

};

const animeList = [ { title: "Shadow Blade", genre: "Action", image: "https://images.unsplash.com/photo-1541560052-5e137f229371?q=80&w=800&auto=format&fit=crop", }, { title: "Sky Warriors", genre: "Fantasy", image: "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?q=80&w=800&auto=format&fit=crop", }, { title: "Cyber Tokyo", genre: "Sci‑Fi", image: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?q=80&w=800&auto=format&fit=crop", }, { title: "Moon Heart", genre: "Romance", image: "https://images.unsplash.com/photo-1493246507139-91e8fad9978e?q=80&w=800&auto=format&fit=crop", }, ];

return ( <div className="min-h-screen bg-black text-white p-4"> <div className="max-w-6xl mx-auto"> <div className="flex items-center justify-between mb-6"> <h1 className="text-4xl font-bold text-pink-500">XenoTaku</h1> {user ? ( <div className="bg-zinc-800 px-4 py-2 rounded-2xl text-sm"> {user.name} </div> ) : ( <button
onClick={handleLogin}
className="bg-pink-500 hover:bg-pink-600 px-4 py-2 rounded-2xl shadow-lg"
> Firebase Login </button> )} </div>

<div className="bg-zinc-900 rounded-3xl p-6 mb-8 shadow-2xl">
      <h2 className="text-3xl font-bold mb-3">Watch Anime Anytime</h2>
      <p className="text-zinc-400 mb-5">
        Your own anime streaming app UI template.
      </p>

      <input
        type="text"
        placeholder="Search anime..."
        className="w-full p-3 rounded-2xl bg-zinc-800 border border-zinc-700 outline-none"
      />
    </div>

    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      {animeList.map((anime, index) => (
        <div
          key={index}
          className="bg-zinc-900 rounded-3xl overflow-hidden shadow-xl hover:scale-105 transition-transform"
        >
          <img
            src={anime.image}
            alt={anime.title}
            className="w-full h-60 object-cover"
          />

          <div className="p-4">
            <h3 className="text-xl font-semibold">{anime.title}</h3>
            <p className="text-zinc-400 mb-4">{anime.genre}</p>

            <button className="w-full bg-pink-500 hover:bg-pink-600 py-2 rounded-2xl">
              Watch Now
            </button>
          </div>
        </div>
      ))}
    </div>

    <div className="mt-10 text-center text-zinc-500 text-sm">
      Made with ❤️ for anime lovers.
    </div>
  </div>
</div>

); }# Bani-Anime
