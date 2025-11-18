import React, { useState } from "react";

const CrosswordPuzzle = () => {
  // Grid 15x15 ("" berarti kotak hitam)
  const grid = Array(15)
    .fill(null)
    .map(() => Array(15).fill(""));

  // Masukkan koordinat kotak putih berdasarkan semua kata
  const fillWord = (word, row, col, direction) => {
    for (let i = 0; i < word.length; i++) {
      if (direction === "across") grid[row][col + i] = word[i];
      else grid[row + i][col] = word[i];
    }
  };

  // ACROSS
  fillWord("ANGGREKHITAM", 1, 1, "across");
  fillWord("MENANTI", 3, 1, "across");
  fillWord("BANGKIRAI", 5, 1, "across");
  fillWord("ULIN", 7, 1, "across");
  fillWord("ASAMPUTAR", 9, 1, "across");
  fillWord("BANGKINANG", 11, 1, "across");
  fillWord("IHAU", 13, 1, "across");
  fillWord("KALANGKALA", 3, 5, "across");
  fillWord("KAPUL", 5, 11, "across");
  fillWord("MANGROVE", 9, 11, "across");

  // DOWN
  fillWord("ENDEMIK", 1, 1, "down");
  fillWord("FLORA", 1, 4, "down");
  fillWord("KONSERVASI", 1, 7, "down");
  fillWord("BIJI", 1, 11, "down");
  fillWord("SEMAI", 2, 3, "down");
  fillWord("HABITAT", 2, 8, "down");
  fillWord("POLLEN", 4, 6, "down");
  fillWord("EKOSISTEM", 6, 2, "down");
  fillWord("ULIN", 8, 11, "down");
  fillWord("SEHAT", 10, 5, "down");

  // Atur state input user
  const [userInput, setUserInput] = useState(
    grid.map(row => row.map(cell => (cell !== "" ? "" : null)))
  );

  const handleChange = (r, c, value) => {
    if (grid[r][c] === "") return; // kotak hitam
    const updated = userInput.map(row => [...row]);
    updated[r][c] = value.toUpperCase();
    setUserInput(updated);
  };

  const checkAnswers = () => {
    let correct = 0;
    let total = 0;

    grid.forEach((row, r) => {
      row.forEach((cell, c) => {
        if (cell !== "") {
          total++;
          if (userInput[r][c] === cell) correct++;
        }
      });
    });

    alert(`Skor Anda: ${correct} dari ${total} huruf benar!`);
  };

  return (
    <div className="p-6 max-w-4xl mx-auto">
      <h1 className="text-3xl font-bold text-center mb-2 text-green-800">
        🌿 Teka-Teki Silang Flora Endemik Indonesia 🌿
      </h1>

      <div className="inline-block bg-white p-4 rounded-lg shadow-lg mx-auto">
        {grid.map((row, r) => (
          <div key={r} className="flex">
            {row.map((cell, c) => (
              <div
                key={`${r}-${c}`}
                className={`w-10 h-10 border ${
                  cell === "" ? "bg-black" : "bg-white"
                }`}
              >
                {cell !== "" && (
                  <input
                    maxLength="1"
                    className="w-full h-full text-center text-lg font-bold focus:bg-yellow-100"
                    value={userInput[r][c]}
                    onChange={(e) => handleChange(r, c, e.target.value)}
                  />
                )}
              </div>
            ))}
          </div>
        ))}
      </div>

      <button
        onClick={checkAnswers}
        className="mt-4 px-6 py-3 bg-green-600 text-white rounded-lg font-semibold hover:bg-green-700 block mx-auto"
      >
        Periksa Jawaban
      </button>

      <div className="mt-6 grid grid-cols-2 gap-6">
        <div>
          <h2 className="font-bold text-xl text-green-700">➡️ Mendatar</h2>
          <ol className="list-decimal ml-5">
            <li>Anggrek langka berwarna hitam (13)</li>
            <li>Pohon “menanti” khas hutan Indonesia (7)</li>
            <li>Kayu bangkirai yang keras (9)</li>
            <li>Pohon ulin, kayu besi (4)</li>
            <li>Buah asam putar (9)</li>
            <li>Buah bangkinang (10)</li>
            <li>Buah ihau (4)</li>
            <li>Buah kalangkala (10)</li>
            <li>Buah kapul (5)</li>
            <li>Hutan mangrove (8)</li>
          </ol>
        </div>

        <div>
          <h2 className="font-bold text-xl text-green-700">⬇️ Menurun</h2>
          <ol className="list-decimal ml-5">
            <li>Spesies khas satu daerah (7)</li>
            <li>Kumpulan tumbuhan (5)</li>
            <li>Pelestarian alam (10)</li>
            <li>Calon tanaman dari benih (4)</li>
            <li>Menyemai bibit (5)</li>
            <li>Tempat hidup makhluk (7)</li>
            <li>Serbuk sari (6)</li>
            <li>Sistem kehidupan (8)</li>
            <li>Kayu ulin lagi (4)</li>
            <li>Kondisi tubuh yang baik (5)</li>
          </ol>
        </div>
      </div>
    </div>
  );
};

export default CrosswordPuzzle;