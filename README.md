import React from “react”;

export default function MassPlanTracker() {
const days = [“Dushanba”,“Seshanba”,“Chorshanba”,“Payshanba”,“Juma”,“Shanba”,“Yakshanba”];

const mealPlan = [
{ meal: “08:00 Nonushta”, foods: “5 tuxum, suli, banan, asal”, note: “Protein + energiya” },
{ meal: “11:00 2-Ovqat”, foods: “Tvorog/qatiq, non, yeryong’oq”, note: “Qo’shimcha kaloriya” },
{ meal: “14:00 Tushlik”, foods: “250g tovuq/go’sht, guruch/grechka, sabzavot”, note: “Asosiy massa ovqati” },
{ meal: “17:30 Pre-workout”, foods: “Kartoshka/guruch, tuxum yoki tovuq”, note: “Trening energiyasi” },
{ meal: “22:00 Post-workout”, foods: “Tovuq/tuxum, guruch, tvorog”, note: “Tiklanish” }
];

const forbiddenFoods = [
“Fast food”,
“Gazli ichimliklar”,
“Chips”,
“Ortiqcha shakar”,
“Alkogol”
];

const storageKey = “mass-tracker-pro”;
const weightKey = “mass-weight-pro”;

const getInitialProgress = () => {
if (typeof window === “undefined”) return {};
const saved = localStorage.getItem(storageKey);
return saved ? JSON.parse(saved) : days.reduce((acc, d) => ({ …acc, [d]: false }), {});
};

const getInitialWeight = () => {
if (typeof window === “undefined”) return “85”;
return localStorage.getItem(weightKey) || “85”;
};

const [progress, setProgress] = React.useState(getInitialProgress);
const [weight, setWeight] = React.useState(getInitialWeight);
const [water, setWater] = React.useState(0);

React.useEffect(() => {
localStorage.setItem(storageKey, JSON.stringify(progress));
}, [progress]);

React.useEffect(() => {
localStorage.setItem(weightKey, weight);
}, [weight]);

const toggleDay = (day) => {
setProgress({ …progress, [day]: !progress[day] });
};

const completed = Object.values(progress).filter(Boolean).length;

return (


MUKAMMAL MASSA NABOR TRACKER
Toza bulk • 5 mahal dieta • Budget


  <div className="max-w-md mx-auto p-4 space-y-5">
    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Joriy vazn</h2>
      <input
        type="number"
        value={weight}
        onChange={(e) => setWeight(e.target.value)}
        className="w-full border rounded-2xl p-3 text-lg"
        placeholder="kg"
      />
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">5 Mahal Dieta</h2>
      <div className="space-y-3">
        {mealPlan.map((item, idx) => (
          <div key={idx} className="border rounded-2xl p-3">
            <p className="font-medium">{item.meal}</p>
            <p className="text-sm">{item.foods}</p>
            <p className="text-xs text-gray-500">{item.note}</p>
          </div>
        ))}
      </div>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Suv Tracking</h2>
      <div className="flex items-center gap-3">
        <button onClick={() => setWater(Math.max(0, water - 1))} className="px-4 py-2 rounded-2xl bg-gray-200">-</button>
        <div className="flex-1 text-center text-xl font-bold">{water} L</div>
        <button onClick={() => setWater(water + 1)} className="px-4 py-2 rounded-2xl bg-gray-200">+</button>
      </div>
      <p className="text-sm text-gray-500 mt-2">Maqsad: 3–4 litr</p>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Cheklash kerak</h2>
      <ul className="list-disc pl-5 text-sm text-gray-700 space-y-1">
        {forbiddenFoods.map((food, idx) => (
          <li key={idx}>{food}</li>
        ))}
      </ul>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Haftalik Check-list</h2>
      <div className="space-y-2">
        {days.map((day) => (
          <button
            key={day}
            onClick={() => toggleDay(day)}
            className={`w-full flex justify-between p-3 rounded-2xl ${progress[day] ? "bg-green-100" : "bg-gray-100"}`}
          >
            <span>{day}</span>
            <span>{progress[day] ? "✅" : "⬜"}</span>
          </button>
        ))}
      </div>
      <div className="mt-4">
        <div className="w-full bg-gray-200 h-3 rounded-full">
          <div className="bg-black h-3 rounded-full" style={{ width: `${(completed / 7) * 100}%` }} />
        </div>
        <p className="text-sm mt-2">Bajarildi: {completed}/7 kun</p>
      </div>
    </div>
  </div>
</div>

);
}  <div className="max-w-md mx-auto p-4 space-y-5">
    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Joriy vazn</h2>
      <input
        type="number"
        value={weight}
        onChange={(e) => setWeight(e.target.value)}
        className="w-full border rounded-2xl p-3 text-lg"
        placeholder="kg"
      />
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">5 Mahal Dieta</h2>
      <div className="space-y-3">
        {mealPlan.map((item, idx) => (
          <div key={idx} className="border rounded-2xl p-3">
            <p className="font-medium">{item.meal}</p>
            <p className="text-sm">{item.foods}</p>
            <p className="text-xs text-gray-500">{item.note}</p>
          </div>
        ))}
      </div>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Suv Tracking</h2>
      <div className="flex items-center gap-3">
        <button onClick={() => setWater(Math.max(0, water - 1))} className="px-4 py-2 rounded-2xl bg-gray-200">-</button>
        <div className="flex-1 text-center text-xl font-bold">{water} L</div>
        <button onClick={() => setWater(water + 1)} className="px-4 py-2 rounded-2xl bg-gray-200">+</button>
      </div>
      <p className="text-sm text-gray-500 mt-2">Maqsad: 3–4 litr</p>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Cheklash kerak</h2>
      <ul className="list-disc pl-5 text-sm text-gray-700 space-y-1">
        {forbiddenFoods.map((food, idx) => (
          <li key={idx}>{food}</li>
        ))}
      </ul>
    </div>

    <div className="bg-white rounded-3xl shadow-lg p-5">
      <h2 className="font-semibold text-lg mb-3">Haftalik Check-list</h2>
      <div className="space-y-2">
        {days.map((day) => (
          <button
            key={day}
            onClick={() => toggleDay(day)}
            className={`w-full flex justify-between p-3 rounded-2xl ${progress[day] ? "bg-green-100" : "bg-gray-100"}`}
          >
            <span>{day}</span>
            <span>{progress[day] ? "✅" : "⬜"}</span>
          </button>
        ))}
      </div>
      <div className="mt-4">
        <div className="w-full bg-gray-200 h-3 rounded-full">
          <div className="bg-black h-3 rounded-full" style={{ width: `${(completed / 7) * 100}%` }} />
        </div>
        <p className="text-sm mt-2">Bajarildi: {completed}/7 kun</p>
      </div>
    </div>
  </div>
</div>
