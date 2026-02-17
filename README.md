# HyperArcade400-
import React, { useState, useMemo } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { motion } from "framer-motion";

// ------------------------------
// GAME GENERATOR
// ------------------------------

const categories = [
  "Arcade",
  "Puzzle",
  "Reaction",
  "Strategy",
  "Math",
  "Memory",
  "Sports",
  "Logic",
];

const templates = [
  "Speed Tap",
  "Number Rush",
  "Pattern Match",
  "Quick Think",
  "Color Chase",
  "Goal Shot",
  "Brain Flip",
  "Reflex Dash",
];

// Generate 400+ games automatically
const games = Array.from({ length: 420 }).map((_, i) => ({
  id: i + 1,
  name: `${templates[i % templates.length]} ${i + 1}`,
  category: categories[i % categories.length],
}));

// ------------------------------
// MINI GAMES
// ------------------------------

function SpeedTapGame() {
  const [score, setScore] = useState(0);
  const [time, setTime] = useState(10);

  React.useEffect(() => {
    if (time <= 0) return;
    const timer = setTimeout(() => setTime((t) => t - 1), 1000);
    return () => clearTimeout(timer);
  }, [time]);

  return (
    <div className="flex flex-col items-center gap-4">
      <p className="text-lg">Time: {time}s</p>
      <p className="text-xl font-bold">Score: {score}</p>
      <Button
        className="text-lg"
        disabled={time <= 0}
        onClick={() => setScore((s) => s + 1)}
      >
        TAP FAST
      </Button>
    </div>
  );
}

function MathRushGame() {
  const [a, setA] = useState(1);
  const [b, setB] = useState(1);
  const [answer, setAnswer] = useState("");
  const [score, setScore] = useState(0);

  const newQuestion = () => {
    setA(Math.floor(Math.random() * 10));
    setB(Math.floor(Math.random() * 10));
    setAnswer("");
  };

  React.useEffect(newQuestion, []);

  const submit = () => {
    if (Number(answer) === a + b) {
      setScore((s) => s + 1);
    }
    newQuestion();
  };

  return (
    <div className="flex flex-col items-center gap-3">
      <p className="text-xl">{a} + {b} = ?</p>
      <Input
        value={answer}
        onChange={(e) => setAnswer(e.target.value)}
        className="w-32 text-center"
      />
      <Button onClick={submit}>Submit</Button>
      <p>Score: {score}</p>
    </div>
  );
}

function MemoryGame() {
  const [sequence, setSequence] = useState([1]);
  const [input, setInput] = useState("");

  const nextRound = () => {
    setSequence((s) => [...s, Math.ceil(Math.random() * 4)]);
    setInput("");
  };

  return (
    <div className="flex flex-col items-center gap-3">
      <p>Memorize:</p>
      <p className="font-mono text-lg">{sequence.join(" ")}</p>
      <Input
        placeholder="Type sequence"
        value={input}
        onChange={(e) => setInput(e.target.value)}
      />
      <Button onClick={nextRound}>Next Round</Button>
    </div>
  );
}

// Select which mini-game to render
function GameRenderer({ game }) {
  if (!game) return <p>Select a game</p>;

  const type = game.id % 3;

  if (type === 0) return <SpeedTapGame />;
  if (type === 1) return <MathRushGame />;
  return <MemoryGame />;
}

// ------------------------------
// MAIN APP
// ------------------------------

export default function HyperArcade400() {
  const [search, setSearch] = useState("");
  const [selectedGame, setSelectedGame] = useState(null);

  const filteredGames = useMemo(() => {
    return games.filter((g) =>
      g.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [search]);

  return (
    <div className="min-h-screen p-6 bg-gradient-to-br from-slate-900 to-black text-white">
      <motion.h1
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="text-4xl font-bold mb-4"
      >
        🎮 HyperArcade 400+
      </motion.h1>

      <Input
        placeholder="Search games..."
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        className="mb-6 text-black"
      />

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        <Card className="bg-slate-800">
          <CardContent className="p-4 max-h-[600px] overflow-y-auto">
            <h2 className="text-xl mb-3">Game Library ({filteredGames.length})</h2>
            <div className="flex flex-col gap-2">
              {filteredGames.map((game) => (
                <Button
                  key={game.id}
                  variant="secondary"
                  onClick={() => setSelectedGame(game)}
                >
                  #{game.id} — {game.name}
                </Button>
              ))}
            </div>
          </CardContent>
        </Card>

        <Card className="md:col-span-2 bg-slate-800">
          <CardContent className="p-6 flex justify-center items-center min-h-[400px]">
            <GameRenderer game={selectedGame} />
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
