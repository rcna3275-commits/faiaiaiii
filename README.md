import React, { useState, useEffect } from 'react';
import { 
  Rocket, 
  BookOpen, 
  Sparkles, 
  Award, 
  ChevronRight, 
  RotateCcw, 
  Volume2, 
  VolumeX, 
  Info, 
  ArrowLeft, 
  Compass, 
  CheckCircle2, 
  XCircle,
  HelpCircle,
  User,
  Star
} from 'lucide-react';

// ข้อมูลดาวเคราะห์และคำศัพท์ภาษาจีนดาราศาสตร์
const ASTRO_VOCAB = [
  { id: 'sun', zh: '太阳', pinyin: 'tài yáng', th: 'ดวงอาทิตย์', symbol: '☀️', color: 'from-amber-400 to-red-600', desc: 'เป็นดาวฤกษ์ที่เป็นศูนย์กลางของระบบสุริยะ แหล่งพลังงานที่สำคัญที่สุดของสิ่งมีชีวิต', element: 'ธาตุไฟ (ในระบบหยินหยาง คือ พลังหยางขั้นสุด)' },
  { id: 'mercury', zh: '水星', pinyin: 'shuǐ xīng', th: 'ดาวพุธ', symbol: '☿️', emoji: '🪐', color: 'from-gray-400 to-blue-500', desc: 'ดาวเคราะห์ที่อยู่ใกล้ดวงอาทิตย์ที่สุด ในภาษาจีนคำว่า 水 (shuǐ) แปลว่า น้ำ', element: 'ธาตุน้ำ (ดาวแห่งน้ำ)' },
  { id: 'venus', zh: '金星', pinyin: 'jīn xīng', th: 'ดาวศุกร์', symbol: '♀️', emoji: '⭐', color: 'from-yellow-300 to-amber-500', desc: 'ดาวเคราะห์ที่สว่างที่สุดบนท้องฟ้ายามค่ำคืน ในภาษาจีนคำว่า 金 (jīn) แปลว่า ทองหรือโลหะ', element: 'ธาตุทอง/โลหะ (ดาวแห่งทอง)' },
  { id: 'earth', zh: '地球', pinyin: 'dì qiú', th: 'โลก', symbol: '🌍', color: 'from-blue-400 to-emerald-500', desc: 'บ้านของเรา ดาวเคราะห์ดวงเดียวที่มีสิ่งมีชีวิตและมีน้ำในสถานะของเหลวปริมาณมาก', element: 'ดินและน้ำ (地 แปลว่า แผ่นดิน, 球 แปลว่า ทรงกลม)' },
  { id: 'moon', zh: '月球', pinyin: 'yuè qiú', th: 'ดวงจันทร์', symbol: '🌙', color: 'from-slate-200 to-slate-400', desc: 'ดาวบริวารเพียงดวงเดียวของโลก ส่องสว่างในยามค่ำคืนและมีอิทธิพลต่อปรากฏการณ์น้ำขึ้น-น้ำลง', element: 'พลังหยิน (ดวงจันทร์เป็นตัวแทนของความสงบและกลางคืน)' },
  { id: 'mars', zh: '火星', pinyin: 'huǒ xīng', th: 'ดาวอังคาร', symbol: '♂️', emoji: '🔴', color: 'from-red-500 to-orange-600', desc: 'ดาวเคราะห์สีแดงเนื่องจากมีเหล็กออกไซด์อยู่มากบนพื้นผิว ในภาษาจีนคำว่า 火 (huǒ) แปลว่า ไฟ', element: 'ธาตุไฟ (ดาวแห่งไฟ)' },
  { id: 'jupiter', zh: '木星', pinyin: 'mù xīng', th: 'ดาวพฤหัสบดี', symbol: '♃', emoji: '🟤', color: 'from-amber-600 to-yellow-700', desc: 'ดาวเคราะห์ที่ใหญ่ที่สุดในระบบสุริยะ ในภาษาจีนคำว่า 木 (mù) แปลว่า ไม้', element: 'ธาตุไม้ (ดาวแห่งไม้)' },
  { id: 'saturn', zh: '土星', pinyin: 'tǔ xīng', th: 'ดาวเสาร์', symbol: '♄', emoji: '🪐', color: 'from-yellow-600 to-yellow-800', desc: 'ดาวเคราะห์ที่มีวงแหวนน้ำแข็งและหินล้อมรอบอย่างสวยงาม ในภาษาจีนคำว่า 土 (tǔ) แปลว่า ดิน', element: 'ธาตุนัน (ดาวแห่งดิน)' },
  { id: 'uranus', zh: '天王星', pinyin: 'tiān wáng xīng', th: 'ดาวยูเรนัส', symbol: '⛢', emoji: '🔵', color: 'from-cyan-400 to-teal-500', desc: 'ดาวเคราะห์ยักษ์น้ำแข็งสีฟ้าอ่อน หมุนตะแคงเกือบ 90 องศา คำว่า 天王 แปลว่า ราชาแห่งท้องฟ้า', element: 'ราชาแห่งท้องฟ้า' },
  { id: 'neptune', zh: '海王星', pinyin: 'hǎi wáng xīng', th: 'ดาวเนปจูน', symbol: '♆', emoji: '🔷', color: 'from-blue-600 to-indigo-900', desc: 'ดาวเคราะห์ที่อยู่ไกลที่สุด มีพายุรุนแรงและมีสีน้ำเงินเข้ม คำว่า 海王 แปลว่า ราชาแห่งมหาสมุทร', element: 'ราชาแห่งมหาสมุทร' },
  { id: 'astronaut', zh: '宇航员', pinyin: 'yǔ háng yuán', th: 'นักบินอวกาศ', symbol: '👨‍🚀', color: 'from-purple-400 to-pink-500', desc: 'ผู้ที่ได้รับการฝึกฝนให้เดินทางไปปฏิบัติภารกิจบนยานอวกาศ', element: 'คำศัพท์อวกาศทั่วไป' },
  { id: 'blackhole', zh: '黑洞', pinyin: 'hēi dòng', th: 'หลุมดำ', symbol: '🕳️', color: 'from-purple-900 to-black', desc: 'บริเวณในอวกาศที่มีแรงโน้มถ่วงสูงมาก แม้แต่แสงก็ไม่สามารถเล็ดลอดออกมาได้', element: 'คำศัพท์อวกาศทั่วไป' }
];

export default function App() {
  const [screen, setScreen] = useState('home'); // home, dictionary, match-game, quiz-game, certificate
  const [soundEnabled, setSoundEnabled] = useState(true);
  const [score, setScore] = useState(0);
  const [highScore, setHighScore] = useState(() => {
    try {
      return parseInt(localStorage.getItem('astro_chinese_highscore') || '0', 10);
    } catch (e) {
      return 0;
    }
  });

  // ใช้ CSS custom property สำหรับความสูงของหน้าจอมือถือจริง เพื่อแก้ปัญหาแถบ URL ของ Safari เพี้ยน
  useEffect(() => {
    const setVh = () => {
      let vh = window.innerHeight * 0.01;
      document.documentElement.style.setProperty('--vh', `${vh}px`);
    };
    setVh();
    window.addEventListener('resize', setVh);
    return () => window.removeEventListener('resize', setVh);
  }, []);

  const triggerAudioText = (text) => {
    if (!soundEnabled) return;
    try {
      const speech = new SpeechSynthesisUtterance(text);
      speech.lang = 'zh-CN';
      speech.rate = 0.85;
      window.speechSynthesis.speak(speech);
    } catch (e) {
      console.log("Speech synthesis not supported");
    }
  };

  const updateHighScore = (newScore) => {
    if (newScore > highScore) {
      setHighScore(newScore);
      try {
        localStorage.setItem('astro_chinese_highscore', newScore.toString());
      } catch (e) {
        console.error("Local storage not accessible");
      }
    }
  };

  return (
    <div 
      className="w-full bg-slate-950 text-white flex flex-col items-center justify-between font-sans relative overflow-hidden select-none"
      style={{ minHeight: 'calc(var(--vh, 1vh) * 100)' }}
    >
      {/* สไตล์การ์ด 3D สเปเชียลที่ป้องกันการแสดงผลเพี้ยนบนเบราว์เซอร์เก่าและ GitHub Pages */}
      <style>{`
        .perspective-1000 {
          perspective: 1000px;
        }
        .transform-style-3d {
          transform-style: preserve-3d;
        }
        .backface-hidden {
          backface-visibility: hidden;
          -webkit-backface-visibility: hidden;
        }
        .rotate-y-180 {
          transform: rotateY(180deg);
        }
      `}</style>

      {/* เอฟเฟกต์พื้นหลังอวกาศ */}
      <div className="absolute inset-0 bg-[radial-gradient(ellipse_at_center,_var(--tw-gradient-stops))] from-indigo-950 via-slate-950 to-black z-0"></div>
      
      {/* ดาวระยิบระยับ (Animated Background Stars) */}
      <div className="absolute inset-0 opacity-40 pointer-events-none z-0">
        <div className="absolute w-1 h-1 bg-white rounded-full top-10 left-10 animate-ping duration-1000"></div>
        <div className="absolute w-2 h-2 bg-yellow-200 rounded-full top-24 right-20 animate-pulse"></div>
        <div className="absolute w-1 h-1 bg-blue-300 rounded-full bottom-36 left-28 animate-pulse duration-700"></div>
        <div className="absolute w-2 h-2 bg-purple-300 rounded-full bottom-20 right-32 animate-ping duration-3000"></div>
        <div className="absolute w-1.5 h-1.5 bg-white rounded-full top-1/2 left-12 animate-pulse duration-1000"></div>
        <div className="absolute w-1 h-1 bg-white rounded-full top-1/3 right-1/4 animate-pulse"></div>
      </div>

      {/* แถบด้านบนสุด (Header) */}
      <header className="w-full max-w-md px-4 py-3 flex justify-between items-center z-10 backdrop-blur-md bg-slate-900/40 border-b border-indigo-950/50">
        <div className="flex items-center gap-1.5 cursor-pointer" onClick={() => setScreen('home')}>
          <Rocket className="w-5 h-5 text-indigo-400 animate-bounce" />
          <span className="font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-indigo-300 to-purple-400 tracking-wide text-sm">
            AstroChinese
          </span>
        </div>
        
        <div className="flex items-center gap-2">
          <button 
            onClick={() => setSoundEnabled(!soundEnabled)} 
            className="p-1.5 rounded-full bg-slate-800/80 hover:bg-slate-700 text-indigo-300 border border-indigo-900/50 transition-all active:scale-95"
            title={soundEnabled ? "ปิดเสียงอ่านภาษาจีน" : "เปิดเสียงอ่านภาษาจีน"}
          >
            {soundEnabled ? <Volume2 className="w-4 h-4" /> : <VolumeX className="w-4 h-4" />}
          </button>
          <div className="text-[10px] sm:text-xs bg-indigo-950/60 border border-indigo-800/40 px-2.5 py-1 rounded-full text-indigo-300 font-semibold flex items-center gap-1">
            <Star className="w-3.5 h-3.5 text-yellow-400 fill-yellow-400" />
            สูงสุด: {highScore}
          </div>
        </div>
      </header>

      {/* หน้าจอหลักต่างๆ */}
      <main className="w-full max-w-md flex-grow flex flex-col justify-center px-4 py-3 z-10 overflow-y-auto max-h-[calc(100vh-140px)]">
        {screen === 'home' && (
          <HomeScreen 
            setScreen={setScreen} 
            highScore={highScore}
          />
        )}
        
        {screen === 'dictionary' && (
          <DictionaryScreen 
            onBack={() => setScreen('home')} 
            triggerAudioText={triggerAudioText} 
          />
        )}

        {screen === 'match-game' && (
          <MatchGameScreen 
            onBack={() => setScreen('home')} 
            triggerAudioText={triggerAudioText}
            addScore={(pts) => {
              const newScore = score + pts;
              setScore(newScore);
              updateHighScore(newScore);
            }}
            setScreen={setScreen}
          />
        )}

        {screen === 'quiz-game' && (
          <QuizGameScreen 
            onBack={() => setScreen('home')} 
            triggerAudioText={triggerAudioText}
            updateHighScore={updateHighScore}
            setScreen={setScreen}
          />
        )}

        {screen === 'certificate' && (
          <CertificateScreen 
            onBack={() => {
              setScore(0);
              setScreen('home');
            }} 
          />
        )}
      </main>

      {/* แถบล่างสุดแสดงข้อมูลผู้พัฒนาตลอดเวลา */}
      <footer className="w-full max-w-md py-2.5 text-center text-[10px] text-slate-400/80 z-10 border-t border-slate-900/60 bg-slate-950/90 backdrop-blur-sm flex flex-col items-center justify-center gap-0.5">
        <div className="flex items-center gap-1 text-indigo-300 font-medium">
          <User className="w-2.5 h-2.5 text-indigo-400" />
          <span>ผู้พัฒนาเว็บแอปพลิเคชัน</span>
        </div>
        <p className="font-semibold text-slate-200 text-xs">นางสาว รจนา ปวงชนะชัย ม.6/6 เลขที่ 19</p>
        <p className="text-[8px] text-slate-500">โรงเรียนแม่สะเรียง "บริพัตรศึกษา" • สาระบูรณาการภาษาจีน + ดาราศาสตร์</p>
      </footer>
    </div>
  );
}

/* ==========================================================================
   1. HOME SCREEN
   ========================================================================== */
function HomeScreen({ setScreen, highScore }) {
  return (
    <div className="flex flex-col items-center justify-center py-2 text-center space-y-5">
      {/* โลโก้และอักษรนำสายตา */}
      <div className="relative mb-1">
        <div className="absolute -inset-1 rounded-full bg-gradient-to-r from-cyan-500 via-indigo-500 to-purple-600 opacity-75 blur-md animate-pulse"></div>
        <div className="relative bg-slate-900 p-5 rounded-full border border-indigo-500/30 flex items-center justify-center">
          <Rocket className="w-12 h-12 text-indigo-400 transform -rotate-45 animate-bounce duration-2000" />
        </div>
        <span className="absolute -top-1 -right-4 bg-yellow-400 text-slate-950 text-[9px] font-extrabold px-1.5 py-0.5 rounded-full rotate-12 shadow-lg animate-pulse flex items-center gap-0.5">
          <Sparkles className="w-2.5 h-2.5 fill-slate-950" /> เรียนสนุก!
        </span>
      </div>

      <div className="space-y-0.5">
        <h1 className="text-2xl sm:text-3xl font-black tracking-tight text-white leading-tight">
          ASTRO<span className="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-indigo-300 to-purple-400">CHINESE</span>
        </h1>
        <p className="text-[10px] text-indigo-200 font-medium tracking-wide uppercase">
          ถอดรหัสภาษาจีน ทะยานสู่ทางช้างเผือก
        </p>
        <div className="h-0.5 w-16 bg-gradient-to-r from-transparent via-indigo-500 to-transparent mx-auto my-1.5"></div>
      </div>

      <p className="text-xs text-slate-300 max-w-xs leading-relaxed px-2">
        สนุกไปกับการสำรวจระบบสุริยะ และฝึกฝนคำศัพท์ดาราศาสตร์ภาษาจีนที่เข้าใจง่ายที่สุด พร้อมท้าทายตนเองไปกับมินิเกมด่านอวกาศ!
      </p>

      {/* การเลือกโหมดเกมแบบสวยงาม */}
      <div className="w-full space-y-2.5 px-1">
        {/* โหมด 1: Dictionary */}
        <button 
          onClick={() => setScreen('dictionary')}
          className="w-full group relative overflow-hidden rounded-xl bg-gradient-to-r from-slate-900 via-slate-900 to-indigo-950/50 p-3 border border-indigo-950 hover:border-cyan-500/50 transition-all duration-300 text-left flex items-center justify-between active:scale-98 shadow-md"
        >
          <div className="flex items-center gap-3">
            <div className="bg-gradient-to-br from-cyan-500/20 to-blue-500/20 p-2 rounded-lg border border-cyan-500/30 text-cyan-400 group-hover:scale-105 transition-transform">
              <Compass className="w-5 h-5" />
            </div>
            <div>
              <h3 className="font-bold text-white group-hover:text-cyan-300 transition-colors text-sm flex items-center gap-1.5">
                ดาราจักรคำศัพท์ <span className="text-[9px] bg-cyan-900/80 text-cyan-300 px-1.5 py-0.5 rounded-full font-normal">สำรวจ</span>
              </h3>
              <p className="text-[10px] text-slate-400">แตะเพื่อเรียนรู้อักษรจีน พินอิน และคำศัพท์ดาวเคราะห์</p>
            </div>
          </div>
          <ChevronRight className="w-4 h-4 text-slate-500 group-hover:text-cyan-400 group-hover:translate-x-0.5 transition-all" />
        </button>

        {/* โหมด 2: Memory Match */}
        <button 
          onClick={() => setScreen('match-game')}
          className="w-full group relative overflow-hidden rounded-xl bg-gradient-to-r from-slate-900 via-slate-900 to-purple-950/50 p-3 border border-purple-950 hover:border-purple-500/50 transition-all duration-300 text-left flex items-center justify-between active:scale-98 shadow-md"
        >
          <div className="flex items-center gap-3">
            <div className="bg-gradient-to-br from-purple-500/20 to-pink-500/20 p-2 rounded-lg border border-purple-500/30 text-purple-400 group-hover:scale-105 transition-transform">
              <BookOpen className="w-5 h-5" />
            </div>
            <div>
              <h3 className="font-bold text-white group-hover:text-purple-300 transition-colors text-sm flex items-center gap-1.5">
                การ์ดความจำคอสโม <span className="text-[9px] bg-purple-900/80 text-purple-300 px-1.5 py-0.5 rounded-full font-normal">มินิเกม</span>
              </h3>
              <p className="text-[10px] text-slate-400">จับคู่สัญลักษณ์ภาพอวกาศกับคำภาษาจีน ฝึกฝนสมอง</p>
            </div>
          </div>
          <ChevronRight className="w-4 h-4 text-slate-500 group-hover:text-purple-400 group-hover:translate-x-0.5 transition-all" />
        </button>

        {/* โหมด 3: Quiz Flight */}
        <button 
          onClick={() => setScreen('quiz-game')}
          className="w-full group relative overflow-hidden rounded-xl bg-gradient-to-r from-slate-900 via-slate-900 to-pink-950/50 p-3 border border-pink-950 hover:border-pink-500/50 transition-all duration-300 text-left flex items-center justify-between active:scale-98 shadow-md"
        >
          <div className="flex items-center gap-3">
            <div className="bg-gradient-to-br from-pink-500/20 to-rose-500/20 p-2 rounded-lg border border-pink-500/30 text-pink-400 group-hover:scale-105 transition-transform">
              <Rocket className="w-5 h-5" />
            </div>
            <div>
              <h3 className="font-bold text-white group-hover:text-pink-300 transition-colors text-sm flex items-center gap-1.5">
                ผจญภัยยานอวกาศ <span className="text-[9px] bg-pink-900/80 text-pink-300 px-1.5 py-0.5 rounded-full font-normal">ท้าทาย</span>
              </h3>
              <p className="text-[10px] text-slate-400">บินหลบอุกกาบาตโดยตอบคำศัพท์อวกาศภาษาจีนให้ถูก</p>
            </div>
          </div>
          <ChevronRight className="w-4 h-4 text-slate-500 group-hover:text-pink-400 group-hover:translate-x-0.5 transition-all" />
        </button>
      </div>

      {/* ตราผู้พัฒนา */}
      <div className="pt-1">
        <div className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-indigo-950/40 border border-indigo-900/50 text-[10px] text-indigo-300 max-w-xs">
          <Award className="w-3.5 h-3.5 text-yellow-400 animate-pulse" />
          <span>โครงงานบูรณาการวิชาดาราศาสตร์</span>
        </div>
      </div>
    </div>
  );
}

/* ==========================================================================
   2. GALAXY DICTIONARY
   ========================================================================== */
function DictionaryScreen({ onBack, triggerAudioText }) {
  const [selectedBody, setSelectedBody] = useState(ASTRO_VOCAB[0]);

  return (
    <div className="flex flex-col h-full space-y-3">
      {/* ส่วนบน */}
      <div className="flex items-center justify-between">
        <button 
          onClick={onBack}
          className="flex items-center gap-1.5 text-xs text-slate-400 hover:text-white transition-colors py-1.5 px-2.5 rounded-lg bg-slate-900/60 border border-slate-800"
        >
          <ArrowLeft className="w-3.5 h-3.5" /> ย้อนกลับ
        </button>
        <span className="text-[10px] font-bold text-cyan-400 bg-cyan-950/60 border border-cyan-900/40 px-2.5 py-1 rounded-full flex items-center gap-1">
          <Compass className="w-3 h-3" /> สารานุกรมระบบสุริยะ
        </span>
      </div>

      {/* แถบเลื่อนดาวเคราะห์ด้านบน */}
      <div className="w-full overflow-x-auto flex gap-1.5 pb-2 scrollbar-thin scrollbar-thumb-indigo-900 scrollbar-track-slate-950">
        {ASTRO_VOCAB.map((body) => (
          <button
            key={body.id}
            onClick={() => {
              setSelectedBody(body);
              triggerAudioText(body.zh);
            }}
            className={`flex-shrink-0 px-3 py-1.5 rounded-lg border text-xs font-bold flex items-center gap-1 transition-all duration-200 ${
              selectedBody.id === body.id
                ? 'bg-gradient-to-r from-indigo-500 to-purple-600 text-white border-indigo-400 shadow-md scale-105'
                : 'bg-slate-900/80 text-slate-300 border-indigo-950 hover:bg-slate-800'
            }`}
          >
            <span className="text-base">{body.symbol || body.emoji}</span>
            <span>{body.th}</span>
          </button>
        ))}
      </div>

      {/* รายละเอียดดาวเคราะห์ */}
      {selectedBody && (
        <div className="bg-gradient-to-b from-slate-900 to-indigo-950/80 rounded-xl border border-indigo-900/40 p-4 space-y-4 shadow-xl relative overflow-hidden flex-grow flex flex-col justify-between">
          <div className={`absolute -top-24 -right-24 w-48 h-48 rounded-full bg-gradient-to-br ${selectedBody.color} opacity-10 blur-2xl`}></div>

          <div className="text-center space-y-2 relative z-10">
            <div className={`mx-auto w-16 h-16 rounded-full bg-gradient-to-br ${selectedBody.color} flex items-center justify-center text-3xl shadow-lg border border-white/10 animate-pulse`}>
              {selectedBody.symbol || selectedBody.emoji}
            </div>

            <div className="space-y-0.5">
              <button 
                onClick={() => triggerAudioText(selectedBody.zh)}
                className="group inline-flex items-center gap-1.5 bg-slate-950/80 border border-indigo-900/60 px-3 py-0.5 rounded-full text-indigo-300 hover:text-cyan-300 transition-all active:scale-95"
              >
                <Volume2 className="w-3.5 h-3.5 text-indigo-400" />
                <span className="text-[10px] font-semibold">แตะเพื่อฟังเสียง</span>
              </button>
              
              <h2 className="text-3xl font-extrabold tracking-wider text-white">
                {selectedBody.zh}
              </h2>
              
              <p className="text-sm font-bold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-purple-400 tracking-wide">
                Pinyin: {selectedBody.pinyin}
              </p>
              
              <p className="text-base font-black text-slate-100">
                {selectedBody.th}
              </p>
            </div>
          </div>

          <div className="space-y-2.5 relative z-10 bg-slate-950/60 p-3 rounded-lg border border-indigo-950">
            <div>
              <span className="text-[9px] uppercase tracking-wider text-slate-400 font-bold flex items-center gap-1">
                <Info className="w-3 h-3 text-cyan-400" /> คำอธิบายทางดาราศาสตร์
              </span>
              <p className="text-[11px] text-slate-300 leading-relaxed mt-1">
                {selectedBody.desc}
              </p>
            </div>

            <div className="h-px bg-indigo-950"></div>

            <div>
              <span className="text-[9px] uppercase tracking-wider text-slate-400 font-bold block">
                ความหมายตามระบบธาตุจีน
              </span>
              <span className="text-[11px] text-indigo-300 font-medium">
                {selectedBody.element}
              </span>
            </div>
          </div>

          <button 
            onClick={() => {
              const currentIndex = ASTRO_VOCAB.findIndex(v => v.id === selectedBody.id);
              const nextIndex = (currentIndex + 1) % ASTRO_VOCAB.length;
              setSelectedBody(ASTRO_VOCAB[nextIndex]);
              triggerAudioText(ASTRO_VOCAB[nextIndex].zh);
            }}
            className="w-full bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white font-bold py-2 px-4 rounded-lg transition-all active:scale-95 flex items-center justify-center gap-1.5 text-xs"
          >
            สำรวจดาวถัดไป <ChevronRight className="w-3.5 h-3.5" />
          </button>
        </div>
      )}
    </div>
  );
}

/* ==========================================================================
   3. COSMIC MEMORY MATCH
   ========================================================================== */
function MatchGameScreen({ onBack, triggerAudioText, addScore, setScreen }) {
  const [cards, setCards] = useState([]);
  const [flipped, setFlipped] = useState([]);
  const [solved, setSolved] = useState([]);
  const [moves, setMoves] = useState(0);
  const [gameFinished, setGameFinished] = useState(false);

  useEffect(() => {
    startNewGame();
  }, []);

  const startNewGame = () => {
    const shuffledVocab = [...ASTRO_VOCAB]
      .sort(() => 0.5 - Math.random())
      .slice(0, 6);

    const cardList = [];
    shuffledVocab.forEach((item) => {
      cardList.push({
        id: `${item.id}-a`,
        pairId: item.id,
        type: 'visual',
        content: item.symbol || item.emoji,
        th: item.th,
        color: item.color
      });
      cardList.push({
        id: `${item.id}-b`,
        pairId: item.id,
        type: 'chinese',
        content: item.zh,
        pinyin: item.pinyin,
        color: item.color
      });
    });

    setCards(cardList.sort(() => 0.5 - Math.random()));
    setFlipped([]);
    setSolved([]);
    setMoves(0);
    setGameFinished(false);
  };

  const handleCardClick = (clickedId) => {
    if (flipped.length === 2 || solved.includes(clickedId)) return;
    if (flipped.includes(clickedId)) return;

    const newFlipped = [...flipped, clickedId];
    setFlipped(newFlipped);

    if (newFlipped.length === 2) {
      setMoves(m => m + 1);
      const firstCard = cards.find(c => c.id === newFlipped[0]);
      const secondCard = cards.find(c => c.id === newFlipped[1]);

      if (firstCard.pairId === secondCard.pairId) {
        setSolved(prev => [...prev, firstCard.id, secondCard.id]);
        setFlipped([]);
        addScore(50);
        
        const chineseWord = firstCard.type === 'chinese' ? firstCard.content : secondCard.content;
        triggerAudioText(chineseWord);

        if (solved.length + 2 === cards.length) {
          setGameFinished(true);
        }
      } else {
        setTimeout(() => {
          setFlipped([]);
        }, 1000);
      }
    }
  };

  return (
    <div className="flex flex-col h-full space-y-3">
      {/* ส่วนหัวด่าน */}
      <div className="flex items-center justify-between">
        <button 
          onClick={onBack}
          className="flex items-center gap-1.5 text-xs text-slate-400 hover:text-white transition-colors py-1.5 px-2.5 rounded-lg bg-slate-900/60 border border-slate-800"
        >
          <ArrowLeft className="w-3.5 h-3.5" /> เมนูหลัก
        </button>
        <span className="text-[10px] font-bold text-purple-400 bg-purple-950/60 border border-purple-900/40 px-2.5 py-1 rounded-full flex items-center gap-1">
          <BookOpen className="w-3 h-3" /> การ์ดจับคู่คอสโม
        </span>
      </div>

      <div className="flex justify-between items-center px-1 text-[10px]">
        <span className="text-slate-400">สลับการ์ด: <strong className="text-white">{moves}</strong> ครั้ง</span>
        <span className="text-indigo-300">จับคู่: <strong className="text-white">{solved.length / 2} / 6</strong> คู่</span>
      </div>

      {/* โซนการ์ดเกมที่ปรับโครงสร้างแบบคงที่ 100% ป้องกันการเพี้ยนบน GitHub Pages */}
      {!gameFinished ? (
        <div className="grid grid-cols-3 gap-2 py-1 flex-grow">
          {cards.map((card) => {
            const isFlipped = flipped.includes(card.id) || solved.includes(card.id);
            const isSolved = solved.includes(card.id);

            return (
              <div 
                key={card.id} 
                className="perspective-1000 relative aspect-[3/3.8] w-full"
              >
                <button
                  onClick={() => handleCardClick(card.id)}
                  className="w-full h-full text-left transition-all duration-300 transform-style-3d relative rounded-lg border cursor-pointer active:scale-95"
                >
                  {/* ด้านที่มีลวดลาย (ปิดอยู่) */}
                  <div 
                    className={`absolute inset-0 w-full h-full rounded-lg bg-gradient-to-br from-indigo-950 to-slate-950 border-indigo-800/60 flex flex-col items-center justify-center p-1 backface-hidden shadow-md transition-opacity duration-300 ${
                      isFlipped ? 'opacity-0' : 'opacity-100 z-10'
                    }`}
                  >
                    <div className="w-7 h-7 rounded-full bg-slate-900 flex items-center justify-center border border-indigo-900/40 animate-pulse">
                      <Star className="w-3.5 h-3.5 text-purple-400 fill-purple-400/20" />
                    </div>
                  </div>

                  {/* ด้านข้อมูล (เมื่อเปิดแล้ว) */}
                  <div 
                    className={`absolute inset-0 w-full h-full rounded-lg flex flex-col items-center justify-center p-1.5 backface-hidden border transition-all duration-300 ${
                      isSolved 
                        ? 'bg-emerald-950/80 border-emerald-500/50 text-emerald-300' 
                        : 'bg-slate-900 border-indigo-800 text-white'
                    } ${isFlipped ? 'opacity-100 z-10' : 'opacity-0'}`}
                  >
                    {card.type === 'visual' ? (
                      <div className="text-center">
                        <div className="text-2xl mb-1">{card.content}</div>
                        <div className="text-[9px] font-bold text-slate-300 leading-none">{card.th}</div>
                      </div>
                    ) : (
                      <div className="text-center">
                        <div className="text-base font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 to-amber-400 leading-none mb-0.5">{card.content}</div>
                        <div className="text-[8px] text-indigo-300 leading-tight">{card.pinyin}</div>
                      </div>
                    )}
                  </div>
                </button>
              </div>
            );
          })}
        </div>
      ) : (
        <div className="flex-grow flex flex-col items-center justify-center bg-slate-900/60 rounded-xl border border-indigo-950 p-5 text-center space-y-4">
          <div className="w-14 h-14 rounded-full bg-emerald-950 border border-emerald-500 flex items-center justify-center text-emerald-400 mx-auto animate-bounce">
            <Award className="w-7 h-7" />
          </div>
          <div className="space-y-0.5">
            <h3 className="text-xl font-black text-white">ยินดีด้วยค่ะ! คู่แท้คอสโม</h3>
            <p className="text-xs text-slate-300">
              คุณผ่านการเรียนรู้และความจำดาราศาสตร์ภาษาจีนแล้ว
            </p>
          </div>

          <div className="p-3 bg-slate-950/80 rounded-lg border border-indigo-950 w-full max-w-xs text-[11px] space-y-1">
            <div className="flex justify-between">
              <span className="text-slate-400">สลับการ์ดทั้งหมด:</span>
              <strong className="text-white">{moves} ครั้ง</strong>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">คะแนนสะสมที่ได้รับ:</span>
              <strong className="text-emerald-400">+300 คะแนน</strong>
            </div>
          </div>

          <div className="flex gap-2 w-full max-w-xs">
            <button 
              onClick={startNewGame}
              className="flex-1 bg-slate-800 hover:bg-slate-700 text-white font-bold py-2 px-3 rounded-lg text-xs transition-all active:scale-95 flex items-center justify-center gap-1"
            >
              <RotateCcw className="w-3.5 h-3.5" /> เล่นใหม่
            </button>
            <button 
              onClick={() => setScreen('certificate')}
              className="flex-1 bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-bold py-2 px-3 rounded-lg text-xs transition-all active:scale-95 flex items-center justify-center gap-1 shadow-md"
            >
              <Award className="w-3.5 h-3.5" /> เกียรติบัตร
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

/* ==========================================================================
   4. SPACE FLIGHT QUIZ
   ========================================================================== */
function QuizGameScreen({ onBack, triggerAudioText, updateHighScore, setScreen }) {
  const [questions, setQuestions] = useState([]);
  const [currentIdx, setCurrentIdx] = useState(0);
  const [quizScore, setQuizScore] = useState(0);
  const [fuel, setFuel] = useState(100);
  const [selectedAnswer, setSelectedAnswer] = useState(null);
  const [answerStatus, setAnswerStatus] = useState(null);
  const [quizEnded, setQuizEnded] = useState(false);

  useEffect(() => {
    generateQuestions();
  }, []);

  const generateQuestions = () => {
    const generated = [...ASTRO_VOCAB]
      .sort(() => 0.5 - Math.random())
      .slice(0, 8)
      .map((item, index) => {
        const qType = Math.random() > 0.5 ? 'zh-to-th' : 'th-to-zh';
        const incorrects = ASTRO_VOCAB
          .filter(v => v.id !== item.id)
          .sort(() => 0.5 - Math.random())
          .slice(0, 3);

        const options = [];
        if (qType === 'zh-to-th') {
          options.push({ text: item.th, isCorrect: true, origin: item });
          incorrects.forEach(inc => options.push({ text: inc.th, isCorrect: false, origin: inc }));
        } else {
          options.push({ text: `${item.zh} (${item.pinyin})`, isCorrect: true, origin: item });
          incorrects.forEach(inc => options.push({ text: `${inc.zh} (${inc.pinyin})`, isCorrect: false, origin: inc }));
        }

        return {
          id: index,
          vocab: item,
          type: qType,
          questionText: qType === 'zh-to-th' 
            ? `คำว่า "${item.zh}" มีความหมายตรงกับดาวดวงใด?`
            : `ดาวเคราะห์ดวงใด มีชื่อภาษาจีนว่าอย่างไร?`,
          options: options.sort(() => 0.5 - Math.random())
        };
      });

    setQuestions(generated);
    setCurrentIdx(0);
    setQuizScore(0);
    setFuel(100);
    setSelectedAnswer(null);
    setAnswerStatus(null);
    setQuizEnded(false);
  };

  const handleAnswerSelect = (option, idx) => {
    if (selectedAnswer !== null) return;
    setSelectedAnswer(idx);

    if (option.isCorrect) {
      setAnswerStatus('correct');
      setQuizScore(prev => prev + 100);
      triggerAudioText(questions[currentIdx].vocab.zh);
    } else {
      setAnswerStatus('wrong');
      setFuel(prev => Math.max(0, prev - 25));
    }

    setTimeout(() => {
      setSelectedAnswer(null);
      setAnswerStatus(null);
      
      if (fuel - (option.isCorrect ? 0 : 25) <= 0) {
        endQuizGame();
      } else if (currentIdx + 1 >= questions.length) {
        endQuizGame();
      } else {
        setCurrentIdx(prev => prev + 1);
      }
    }, 1200);
  };

  const endQuizGame = () => {
    setQuizEnded(true);
    updateHighScore(quizScore);
  };

  const currentQuestion = questions[currentIdx];

  return (
    <div className="flex flex-col h-full space-y-3">
      <div className="flex items-center justify-between">
        <button 
          onClick={onBack}
          className="flex items-center gap-1.5 text-xs text-slate-400 hover:text-white transition-colors py-1.5 px-2.5 rounded-lg bg-slate-900/60 border border-slate-800"
        >
          <ArrowLeft className="w-3.5 h-3.5" /> เมนูหลัก
        </button>
        <span className="text-[10px] font-bold text-pink-400 bg-pink-950/60 border border-pink-900/40 px-2.5 py-1 rounded-full flex items-center gap-1 animate-pulse">
          <Rocket className="w-3 h-3" /> ผจญภัยยานอวกาศ
        </span>
      </div>

      {!quizEnded && currentQuestion ? (
        <div className="flex-grow flex flex-col justify-between space-y-3">
          
          {/* ข้อมูลแผงเชื้อเพลิงและพลัง */}
          <div className="bg-slate-900/80 p-3 rounded-lg border border-indigo-950 space-y-1.5">
            <div className="flex justify-between text-[10px] font-bold text-slate-400">
              <span>🚀 ยานพาลุยระบบสุริยะ</span>
              <span>พลังขับเคลื่อน: {fuel}%</span>
            </div>
            
            <div className="w-full bg-slate-950 h-2.5 rounded-full overflow-hidden border border-slate-800 p-0.5">
              <div 
                className={`h-full rounded-full transition-all duration-500 ${
                  fuel <= 30 ? 'bg-red-500 animate-pulse' : fuel <= 60 ? 'bg-yellow-400' : 'bg-gradient-to-r from-emerald-500 to-cyan-500'
                }`}
                style={{ width: `${fuel}%` }}
              ></div>
            </div>

            <div className="flex justify-between text-[10px] pt-0.5">
              <span>ข้อที่: <strong className="text-white">{currentIdx + 1} / {questions.length}</strong></span>
              <span className="text-pink-400 font-bold">คะแนน: {quizScore}</span>
            </div>
          </div>

          {/* แผงคำถามอักษร */}
          <div className="bg-slate-900 rounded-xl border border-indigo-900/40 p-4 space-y-2 flex-grow flex flex-col justify-center">
            <h4 className="text-xs text-slate-300 font-medium text-center">
              {currentQuestion.questionText}
            </h4>
            
            {currentQuestion.type === 'zh-to-th' ? (
              <div className="text-center py-1">
                <span className="text-3xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 via-amber-400 to-orange-400 tracking-wider">
                  {currentQuestion.vocab.zh}
                </span>
                <span className="block text-xs text-indigo-300 font-bold">({currentQuestion.vocab.pinyin})</span>
              </div>
            ) : (
              <div className="text-center py-1">
                <span className="text-2xl font-extrabold text-white">
                  "{currentQuestion.vocab.th}"
                </span>
              </div>
            )}
          </div>

          {/* ปุ่มตัวเลือก */}
          <div className="grid grid-cols-1 gap-2">
            {currentQuestion.options.map((option, idx) => {
              let btnClass = "bg-slate-900 hover:bg-slate-800 text-slate-200 border-indigo-950";
              let iconElement = <HelpCircle className="w-3.5 h-3.5 text-slate-500" />;

              if (selectedAnswer !== null) {
                if (option.isCorrect) {
                  btnClass = "bg-emerald-950/80 border-emerald-500 text-emerald-300";
                  iconElement = <CheckCircle2 className="w-3.5 h-3.5 text-emerald-400" />;
                } else if (selectedAnswer === idx) {
                  btnClass = "bg-red-950/80 border-red-500 text-red-300";
                  iconElement = <XCircle className="w-3.5 h-3.5 text-red-400" />;
                } else {
                  btnClass = "opacity-40 bg-slate-950 text-slate-500 border-slate-900 cursor-not-allowed";
                }
              }

              return (
                <button
                  key={idx}
                  disabled={selectedAnswer !== null}
                  onClick={() => handleAnswerSelect(option, idx)}
                  className={`w-full p-3 rounded-lg border text-left font-bold text-xs flex items-center justify-between transition-all active:scale-98 ${btnClass}`}
                >
                  <span>{option.text}</span>
                  {iconElement}
                </button>
              );
            })}
          </div>

        </div>
      ) : (
        <div className="flex-grow flex flex-col items-center justify-center bg-slate-900/60 rounded-xl border border-indigo-950 p-5 text-center space-y-4">
          <div className="w-14 h-14 rounded-full bg-slate-900 border border-pink-500 flex items-center justify-center text-pink-400 mx-auto animate-bounce">
            <Rocket className="w-7 h-7 transform -rotate-45" />
          </div>

          <div className="space-y-0.5">
            <h3 className="text-xl font-black text-white">สิ้นสุดการสำรวจระบบสุริยะ!</h3>
            <p className="text-[11px] text-slate-300">
              {fuel <= 0 
                ? 'เชื้อเพลิงหมดเนื่องจากดาวหางขัดข้อง! แต่คุณทำได้ดีมากๆ' 
                : 'คุณพายานอวกาศผ่านด่านมาได้อย่างปลอดภัยแบบอัศจรรย์'}
            </p>
          </div>

          <div className="p-3 bg-slate-950/80 rounded-lg border border-indigo-950 w-full max-w-xs text-[11px] space-y-1">
            <div className="flex justify-between">
              <span className="text-slate-400">ยานสำรวจ:</span>
              <strong className={fuel <= 0 ? "text-red-400" : "text-emerald-400"}>
                {fuel <= 0 ? "พังทลายเสียหาย" : "ปลอดภัย 100%"}
              </strong>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">คะแนนทำได้จริง:</span>
              <strong className="text-pink-400 font-extrabold">{quizScore} คะแนน</strong>
            </div>
          </div>

          <div className="flex gap-2 w-full max-w-xs">
            <button 
              onClick={generateQuestions}
              className="flex-1 bg-slate-800 hover:bg-slate-700 text-white font-bold py-2 px-3 rounded-lg text-xs transition-all active:scale-95 flex items-center justify-center gap-1"
            >
              <RotateCcw className="w-3.5 h-3.5" /> เริ่มใหม่
            </button>
            <button 
              onClick={() => setScreen('certificate')}
              className="flex-1 bg-gradient-to-r from-pink-500 to-purple-600 text-white font-bold py-2 px-3 rounded-lg text-xs transition-all active:scale-95 flex items-center justify-center gap-1 shadow-md"
            >
              <Award className="w-3.5 h-3.5" /> เกียรติบัตร
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

/* ==========================================================================
   5. CERTIFICATE SCREEN
   ========================================================================== */
function CertificateScreen({ onBack }) {
  return (
    <div className="flex flex-col h-full space-y-3">
      <div className="flex justify-end">
        <button 
          onClick={onBack}
          className="flex items-center gap-1.5 text-xs text-slate-400 hover:text-white transition-colors py-1.5 px-3 rounded-lg bg-slate-900/60 border border-slate-800"
        >
          กลับหน้าหลัก <ArrowLeft className="w-3.5 h-3.5" />
        </button>
      </div>

      <div className="bg-slate-900 rounded-xl border-4 border-yellow-500/60 p-4 text-center space-y-4 relative overflow-hidden shadow-2xl flex-grow flex flex-col justify-between">
        
        {/* ลวดลายตกแต่งขอบมุมสีทอง */}
        <div className="absolute top-0 left-0 w-6 h-6 border-t-2 border-l-2 border-yellow-400"></div>
        <div className="absolute top-0 right-0 w-6 h-6 border-t-2 border-r-2 border-yellow-400"></div>
        <div className="absolute bottom-0 left-0 w-6 h-6 border-b-2 border-l-2 border-yellow-400"></div>
        <div className="absolute bottom-0 right-0 w-8 h-8 border-b-2 border-r-2 border-yellow-400"></div>

        <div className="space-y-0.5 relative z-10">
          <span className="text-[9px] font-extrabold tracking-widest text-yellow-400 uppercase">
            เกียรติบัตรแห่งความอุตสาหะ
          </span>
          <h2 className="text-lg font-black text-white tracking-tight">
            ผู้พิทักษ์ภาษาจีนดาราศาสตร์
          </h2>
          <div className="h-0.5 w-12 bg-yellow-500 mx-auto my-1"></div>
        </div>

        <div className="space-y-2 relative z-10 my-2">
          <p className="text-[11px] text-slate-300 leading-tight">
            ใบประกาศเกียรติคุณฉบับนี้ออกไว้เพื่อแสดงว่าท่านได้รับความรู้และผ่านด่านการทดสอบ
          </p>
          <div className="py-2 px-3 bg-slate-950/80 rounded-lg border border-indigo-950 inline-block max-w-[200px] mx-auto">
            <span className="text-xs font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 via-amber-200 to-white">
              นักสำรวจผู้กล้าหาญ
            </span>
          </div>
          <p className="text-[10px] text-slate-400 leading-relaxed max-w-xs mx-auto">
            ผู้สำเร็จการศึกษาดาราศาสตร์ควบคู่ภาษาจีน ผ่านภารกิจอันท้าทายในวิชาบูรณาการระบบสุริยะ
          </p>
        </div>

        <div className="grid grid-cols-2 gap-2 pt-3 border-t border-slate-800/80 relative z-10 text-[9px]">
          <div className="flex flex-col items-center justify-end">
            <span className="text-slate-400 font-medium">ออกใบรับรองโดย</span>
            <span className="text-slate-200 font-bold">นางสาว รจนา ปวงชนะชัย</span>
            <span className="text-slate-500">ผู้พัฒนาฝ่ายวิชาการ ม.6/6</span>
          </div>
          
          <div className="flex flex-col items-center justify-center">
            <div className="w-10 h-10 rounded-full border-2 border-yellow-500/50 flex items-center justify-center bg-slate-950">
              <Star className="w-5 h-5 text-yellow-400 fill-yellow-400/20" />
            </div>
            <span className="text-yellow-400 font-bold mt-1 text-[7px] uppercase tracking-wider">AstroChinese</span>
          </div>
        </div>
      </div>

      <button 
        onClick={onBack}
        className="w-full bg-gradient-to-r from-yellow-500 to-amber-600 hover:from-yellow-400 hover:to-amber-500 text-slate-950 font-black py-2.5 px-4 rounded-lg text-xs transition-all shadow-md active:scale-95 flex items-center justify-center gap-1.5"
      >
        กลับไปเรียนรู้ต่อในเมนูหลัก
      </button>
    </div>
  );
}
