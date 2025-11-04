import React, { useState, useEffect } from 'react';
import { Heart, Star, Award, Briefcase, Users, Clock, Zap, Target } from 'lucide-react';

export default function FamilyPlanningGame() {
  const [gameState, setGameState] = useState('intro');
  const [playerName, setPlayerName] = useState('');
  const [currentDay, setCurrentDay] = useState(1);
  const [energy, setEnergy] = useState(100);
  const [reputation, setReputation] = useState(0);
  const [coins, setCoins] = useState(0);
  const [inventory, setInventory] = useState([]);
  const [currentPatient, setCurrentPatient] = useState(null);
  const [dialogueStep, setDialogueStep] = useState(0);
  const [badges, setBadges] = useState([]);
  const [notification, setNotification] = useState(null);

  const patients = [
    {
      id: 1,
      name: "Ayşe & Mehmet",
      avatar: "👫",
      mood: "😊",
      urgency: "normal",
      coins: 150,
      background: "bg-gradient-to-br from-pink-100 to-purple-100",
      story: "Yeni evli bir çift. Rüya gibi bir balayı geçirdiler ve şimdi kariyerlerine odaklanmak istiyorlar.",
      dialogue: [
        {
          text: "Merhaba hemşire! Biz yeni evlendik ve 2-3 yıl bebek sahibi olmayı ertelemek istiyoruz.",
          choices: [
            { 
              text: "🎉 Önce tebrikler! Size yardımcı olmaktan mutluluk duyarım.",
              correct: true,
              response: "Teşekkür ederiz! Çok heyecanlıyız ama biraz da karışık durumdayız.",
              points: 20
            },
            { 
              text: "Tamam, hangi yöntemi istiyorsunuz?",
              correct: false,
              response: "Aslında... bilmiyoruz. Bu yüzden size geldik.",
              points: 0
            }
          ]
        },
        {
          text: "Düzenli bir yaşamımız var, her gün ilaç almayı unutmayız. Sizce ne önerirsiniz?",
          choices: [
            { 
              text: "💊 Kombine oral kontraseptif (hap) sizin için ideal olabilir!",
              correct: true,
              response: "Harika! Peki nasıl kullanacağız?",
              points: 30
            },
            { 
              text: "🔪 Kalıcı yöntem olan tüp ligasyonu düşünün.",
              correct: false,
              response: "Ama biz gelecekte çocuk istiyoruz...",
              points: -10
            }
          ]
        },
        {
          text: "Her gün aynı saatte mi almalıyız? Ya unutursak?",
          choices: [
            { 
              text: "⏰ Evet, her gün aynı saatte alın. Telefon alarmı kurun. 12 saatten fazla gecikme olursa ek koruma kullanın.",
              correct: true,
              response: "Anladık! Çok net anlattınız, teşekkürler!",
              points: 30,
              badge: "İletişim Uzmanı"
            },
            { 
              text: "Önemli değil, istediğiniz zaman alabilirsiniz.",
              correct: false,
              response: "Hmm, emin misiniz? İnternette farklı okumuştuk...",
              points: -20
            }
          ]
        }
      ]
    },
    {
      id: 2,
      name: "Zeynep",
      avatar: "🤱",
      mood: "😰",
      urgency: "high",
      coins: 200,
      background: "bg-gradient-to-br from-blue-100 to-green-100",
      story: "3 aylık bebeğini emziren genç bir anne. Yorgun ama bebeğine çok özen gösteriyor.",
      dialogue: [
        {
          text: "Hemşire hanım, çok yorgunum... 3 aylık bebeğim var ve emziriyorum. Tekrar hamile kalmaktan korkuyorum.",
          choices: [
            { 
              text: "❤️ Anladım, hem sizi hem bebeğinizi düşünerek bir çözüm bulalım.",
              correct: true,
              response: "Çok teşekkür ederim... Bebeğime zarar vermeyecek bir şey olmalı.",
              points: 20
            },
            { 
              text: "Zaten emziriyorsunuz, hamile kalamazsınız.",
              correct: false,
              response: "Gerçekten mi? Ama komşum emzirirken hamile kaldı...",
              points: -15
            }
          ]
        },
        {
          text: "Doğum kontrol hapı alabilir miyim? Anne sütümü etkiler mi?",
          choices: [
            { 
              text: "🍼 Mini pill (sadece progesteron) alabilirsiniz. Bebek için güvenli!",
              correct: true,
              response: "Ah ne güzel! Nasıl kullanmalıyım?",
              points: 30
            },
            { 
              text: "Kombine hap (östrojen+progesteron) kullanın.",
              correct: false,
              response: "Ama östrojen süt üretimini azaltmaz mı?",
              points: -10
            }
          ]
        },
        {
          text: "LAM diye bir şey duydum, o nedir?",
          choices: [
            { 
              text: "📋 LAM: Bebek 6 aydan küçük, SADECE anne sütü, adet görmediniz - bu 3'ü varsa %98 korur!",
              correct: true,
              response: "Vay be, bilmiyordum! Çok bilgilendirici oldu.",
              points: 30,
              badge: "Bilgi Hazinesi"
            },
            { 
              text: "Emzirme tek başına yeterli korumadır.",
              correct: false,
              response: "Peki ya adetim gelirse? Hala korur mu?",
              points: -20
            }
          ]
        }
      ]
    },
    {
      id: 3,
      name: "Elif",
      avatar: "👧",
      mood: "😳",
      urgency: "high",
      coins: 180,
      background: "bg-gradient-to-br from-yellow-100 to-orange-100",
      story: "18 yaşında üniversite öğrencisi. Utangaç ama sorularına cevap bulmak istiyor.",
      dialogue: [
        {
          text: "*utangaç* Merhaba... Arkadaşım gönderdi beni. Korunma yöntemleri hakkında bilgi almak istiyorum.",
          choices: [
            { 
              text: "😊 Hoş geldin Elif. Burası güvenli bir alan, sorularını rahatça sorabilirsin. Gizliliğine saygı duyuyorum.",
              correct: true,
              response: "*rahatlar* Teşekkür ederim... Biraz gerginдім.",
              points: 25
            },
            { 
              text: "Ailene söyledin mi geldiğini?",
              correct: false,
              response: "*paniğe kapılır* Hayır! Onlara söyleyecek misiniz?",
              points: -20
            }
          ]
        },
        {
          text: "Sadece hamile kalmamak mı yeterli? Başka nelerden korunmalıyım?",
          choices: [
            { 
              text: "🛡️ Hem gebelik hem de cinsel yolla bulaşan enfeksiyonlardan (CYBE) korunman önemli!",
              correct: true,
              response: "Anladım... Peki her ikisinden birden nasıl korunurum?",
              points: 25
            },
            { 
              text: "Sadece hamilelik önemli, gerisini düşünme.",
              correct: false,
              response: "Ama internette başka şeyler okudum...",
              points: -15
            }
          ]
        },
        {
          text: "En iyi yöntem nedir benim için?",
          choices: [
            { 
              text: "🎯 Çift koruma: Kondom (CYBE'den korur) + doğum kontrol hapı (gebeliği önler). İkisi birlikte en güvenli!",
              correct: true,
              response: "Vay! Bunu hiç düşünmemiştim. Çok mantıklı!",
              points: 35,
              badge: "Koruyucu Melek"
            },
            { 
              text: "Geri çekme yöntemi yeterlidir.",
              correct: false,
              response: "Arkadaşım öyle yaptı ve hamileydi... Başka seçenek yok mu?",
              points: -25
            }
          ]
        }
      ]
    }
  ];

  const shopItems = [
    { id: 1, name: "☕ Kahve", cost: 30, energy: 20, icon: "☕" },
    { id: 2, name: "📚 Ders Kitabı", cost: 100, reputation: 50, icon: "📚" },
    { id: 3, name: "🎧 Müzik", cost: 50, energy: 30, icon: "🎧" },
    { id: 4, name: "💪 Spor", cost: 40, energy: 25, icon: "💪" }
  ];

  useEffect(() => {
    if (notification) {
      const timer = setTimeout(() => setNotification(null), 3000);
      return () => clearTimeout(timer);
    }
  }, [notification]);

  const showNotification = (message, type = 'success') => {
    setNotification({ message, type });
  };

  const startPatientVisit = (patient) => {
    if (energy < 20) {
      showNotification('😴 Çok yorgunsun! Önce dinlen.', 'error');
      return;
    }
    setCurrentPatient(patient);
    setDialogueStep(0);
    setGameState('consultation');
    setEnergy(energy - 20);
  };

  const handleChoice = (choice) => {
    const currentDialogue = currentPatient.dialogue[dialogueStep];
    
    if (choice.correct) {
      setReputation(reputation + choice.points);
      showNotification(`+${choice.points} İtibar! 🌟`, 'success');
      
      if (choice.badge && !badges.includes(choice.badge)) {
        setBadges([...badges, choice.badge]);
        showNotification(`🏆 Yeni Rozet: ${choice.badge}`, 'badge');
      }
    } else {
      if (choice.points < 0) {
        setReputation(Math.max(0, reputation + choice.points));
        showNotification(`${choice.points} İtibar 😕`, 'error');
      }
    }

    setTimeout(() => {
      if (dialogueStep < currentPatient.dialogue.length - 1) {
        setDialogueStep(dialogueStep + 1);
      } else {
        setCoins(coins + currentPatient.coins);
        showNotification(`Tamamlandı! +${currentPatient.coins} 💰`, 'success');
        setCurrentDay(currentDay + 1);
        setGameState('hospital');
        setCurrentPatient(null);
      }
    }, 1500);
  };

  const buyItem = (item) => {
    if (coins >= item.cost) {
      setCoins(coins - item.cost);
      if (item.energy) setEnergy(Math.min(100, energy + item.energy));
      if (item.reputation) setReputation(reputation + item.reputation);
      setInventory([...inventory, item.name]);
      showNotification(`${item.icon} Satın alındı!`, 'success');
    } else {
      showNotification('Yeterli paran yok! 💸', 'error');
    }
  };

  if (gameState === 'intro') {
    return (
      <div className="min-h-screen bg-gradient-to-br from-purple-600 via-pink-500 to-orange-400 flex items-center justify-center p-6">
        <div className="max-w-2xl w-full bg-white rounded-3xl shadow-2xl p-12 text-center animate-fadeIn">
          <div className="text-8xl mb-6">🏥</div>
          <h1 className="text-5xl font-bold bg-gradient-to-r from-purple-600 to-pink-600 bg-clip-text text-transparent mb-4">
            Hemşire Akademisi
          </h1>
          <p className="text-xl text-gray-600 mb-8">Aile Planlaması Danışmanlığı Macerası</p>
          
          <div className="bg-gradient-to-r from-purple-50 to-pink-50 rounded-2xl p-8 mb-8">
            <h2 className="text-2xl font-bold text-gray-800 mb-4">🎮 Oyun Nasıl Oynanır?</h2>
            <div className="text-left space-y-3 text-gray-700">
              <p>✨ Hastanede farklı hastalarla konuş</p>
              <p>💬 Doğru danışmanlık yap ve itibar kazan</p>
              <p>⚡ Enerjini yönet, dinlen ve alışveriş yap</p>
              <p>🏆 Rozetler topla ve uzman hemşire ol!</p>
            </div>
          </div>

          <input
            type="text"
            placeholder="Hemşire adını gir..."
            value={playerName}
            onChange={(e) => setPlayerName(e.target.value)}
            className="w-full px-6 py-4 text-lg border-3 border-purple-300 rounded-xl mb-6 focus:border-purple-500 focus:outline-none"
          />
          
          <button
            onClick={() => playerName && setGameState('hospital')}
            disabled={!playerName}
            className="w-full py-4 bg-gradient-to-r from-purple-600 to-pink-600 text-white text-xl font-bold rounded-xl hover:from-purple-700 hover:to-pink-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all hover:scale-105"
          >
            🚀 Maceraya Başla!
          </button>
        </div>
      </div>
    );
  }

  if (gameState === 'hospital') {
    return (
      <div className="min-h-screen bg-gradient-to-br from-blue-50 via-purple-50 to-pink-50 p-6">
        {notification && (
          <div className={`fixed top-6 right-6 px-6 py-4 rounded-xl shadow-2xl z-50 animate-slideIn ${
            notification.type === 'success' ? 'bg-green-500 text-white' :
            notification.type === 'badge' ? 'bg-yellow-500 text-white' :
            'bg-red-500 text-white'
          }`}>
            {notification.message}
          </div>
        )}

        <div className="max-w-7xl mx-auto">
          <div className="bg-white rounded-3xl shadow-2xl p-6 mb-6">
            <div className="flex items-center justify-between">
              <div>
                <h1 className="text-3xl font-bold text-gray-800">Hemşire {playerName}</h1>
                <p className="text-gray-600">Gün {currentDay} • {badges.length} Rozet</p>
              </div>
              
              <div className="flex gap-4">
                <div className="bg-gradient-to-br from-red-100 to-pink-100 px-6 py-3 rounded-xl">
                  <div className="flex items-center gap-2">
                    <Zap className="text-red-500" size={20} />
                    <div>
                      <div className="text-sm text-gray-600">Enerji</div>
                      <div className="text-2xl font-bold text-red-600">{energy}/100</div>
                    </div>
                  </div>
                </div>
                
                <div className="bg-gradient-to-br from-yellow-100 to-orange-100 px-6 py-3 rounded-xl">
                  <div className="flex items-center gap-2">
                    <Star className="text-yellow-500" size={20} />
                    <div>
                      <div className="text-sm text-gray-600">İtibar</div>
                      <div className="text-2xl font-bold text-yellow-600">{reputation}</div>
                    </div>
                  </div>
                </div>
                
                <div className="bg-gradient-to-br from-green-100 to-emerald-100 px-6 py-3 rounded-xl">
                  <div className="flex items-center gap-2">
                    <span className="text-2xl">💰</span>
                    <div>
                      <div className="text-sm text-gray-600">Para</div>
                      <div className="text-2xl font-bold text-green-600">{coins}</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div className="grid md:grid-cols-3 gap-6 mb-6">
            <div className="md:col-span-2 bg-white rounded-3xl shadow-2xl p-8">
              <h2 className="text-2xl font-bold text-gray-800 mb-6 flex items-center gap-2">
                <Users className="text-blue-600" />
                Bekleme Odası
              </h2>
              
              <div className="space-y-4">
                {patients.map(patient => (
                  <div key={patient.id} className={`${patient.background} rounded-2xl p-6 border-2 border-opacity-50 hover:border-opacity-100 transition-all hover:scale-102`}>
                    <div className="flex items-center justify-between">
                      <div className="flex items-center gap-4">
                        <div className="text-6xl">{patient.avatar}</div>
                        <div>
                          <h3 className="text-xl font-bold text-gray-800">{patient.name}</h3>
                          <p className="text-sm text-gray-600 mb-2">{patient.story}</p>
                          <div className="flex items-center gap-3">
                            <span className="text-2xl">{patient.mood}</span>
                            <span className={`px-3 py-1 rounded-full text-xs font-bold ${
                              patient.urgency === 'high' ? 'bg-red-200 text-red-800' : 'bg-green-200 text-green-800'
                            }`}>
                              {patient.urgency === 'high' ? '🔥 Acil' : '✓ Normal'}
                            </span>
                            <span className="text-sm font-semibold text-green-700">+{patient.coins} 💰</span>
                          </div>
                        </div>
                      </div>
                      
                      <button
                        onClick={() => startPatientVisit(patient)}
                        disabled={energy < 20}
                        className="px-6 py-3 bg-gradient-to-r from-blue-600 to-purple-600 text-white font-bold rounded-xl hover:from-blue-700 hover:to-purple-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all hover:scale-105"
                      >
                        Görüş
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            </div>

            <div className="space-y-6">
              <div className="bg-white rounded-3xl shadow-2xl p-6">
                <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
                  <Briefcase className="text-purple-600" />
                  Mağaza
                </h2>
                <div className="space-y-3">
                  {shopItems.map(item => (
                    <div key={item.id} className="bg-gradient-to-r from-purple-50 to-pink-50 rounded-xl p-4">
                      <div className="flex items-center justify-between mb-2">
                        <span className="font-bold text-gray-800">{item.name}</span>
                        <span className="text-2xl">{item.icon}</span>
                      </div>
                      <div className="flex items-center justify-between">
                        <span className="text-sm text-gray-600">{item.cost} 💰</span>
                        <button
                          onClick={() => buyItem(item)}
                          disabled={coins < item.cost}
                          className="px-4 py-2 bg-purple-600 text-white text-sm font-bold rounded-lg hover:bg-purple-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
                        >
                          Satın Al
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              </div>

              {badges.length > 0 && (
                <div className="bg-white rounded-3xl shadow-2xl p-6">
                  <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
                    <Award className="text-yellow-600" />
                    Rozetlerim
                  </h2>
                  <div className="space-y-2">
                    {badges.map((badge, idx) => (
                      <div key={idx} className="bg-gradient-to-r from-yellow-50 to-orange-50 rounded-xl p-3 flex items-center gap-3">
                        <span className="text-2xl">🏆</span>
                        <span className="font-semibold text-gray-800">{badge}</span>
                      </div>
                    ))}
                  </div>
                </div>
              )}
            </div>
          </div>
        </div>
      </div>
    );
  }

  if (gameState === 'consultation') {
    const dialogue = currentPatient.dialogue[dialogueStep];
    
    return (
      <div className={`min-h-screen ${currentPatient.background} p-6 flex items-center justify-center`}>
        <div className="max-w-4xl w-full">
          <div className="bg-white rounded-3xl shadow-2xl p-8 mb-6">
            <div className="flex items-center gap-4 mb-6">
              <div className="text-7xl">{currentPatient.avatar}</div>
              <div>
                <h2 className="text-3xl font-bold text-gray-800">{currentPatient.name}</h2>
                <p className="text-gray-600">Muayene Odası • Adım {dialogueStep + 1}/{currentPatient.dialogue.length}</p>
              </div>
            </div>

            <div className="bg-gray-100 rounded-2xl p-6 mb-6">
              <p className="text-lg text-gray-800 leading-relaxed">{dialogue.text}</p>
            </div>

            <div className="space-y-3">
              {dialogue.choices.map((choice, idx) => (
                <button
                  key={idx}
                  onClick={() => handleChoice(choice)}
                  className="w-full p-6 bg-gradient-to-r from-blue-50 to-purple-50 hover:from-blue-100 hover:to-purple-100 rounded-2xl text-left transition-all hover:scale-102 border-2 border-transparent hover:border-blue-400"
                >
                  <p className="text-lg text-gray-800">{choice.text}</p>
                </button>
              ))}
            </div>
          </div>

          <div className="flex gap-4 justify-center">
            <div className="bg-white px-6 py-3 rounded-xl shadow-lg">
              <div className="flex items-center gap-2">
                <Clock className="text-blue-500" size={20} />
                <span className="font-semibold text-gray-700">Gün {currentDay}</span>
              </div>
            </div>
            <div className="bg-white px-6 py-3 rounded-xl shadow-lg">
              <div className="flex items-center gap-2">
                <Star className="text-yellow-500" size={20} />
                <span className="font-semibold text-gray-700">{reputation} İtibar</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    );
  }
}