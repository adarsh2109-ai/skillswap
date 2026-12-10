import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import {
  getFirestore,
  collection,
  doc,
  setDoc,
  addDoc,
  updateDoc,
  onSnapshot
} from 'firebase/firestore';
import {
  Sparkles,
  BookOpen,
  Users,
  Compass,
  Zap,
  MessageSquare,
  Calendar,
  CreditCard,
  Bell,
  Settings,
  Shield,
  LogOut,
  LogIn,
  UserPlus,
  Search,
  Star,
  CheckCircle2,
  XCircle,
  Clock,
  AlertTriangle,
  Sun,
  Moon,
  Menu,
  X,
  Plus,
  Trash2,
  Edit3,
  Send,
  IndianRupee,
  Flag,
  Ban,
  Check,
  RefreshCw,
  MapPin,
  GraduationCap,
  ArrowRight,
  HeartHandshake,
  ShieldCheck,
  Lock,
  UserCheck
} from 'lucide-react';
import {
  ResponsiveContainer,
  BarChart,
  Bar,
  XAxis,
  YAxis,
  Tooltip,
  CartesianGrid,
  PieChart,
  Pie,
  Cell
} from 'recharts';

// ============================================================================
// 1. FIREBASE INITIALIZATION & STRICT PATH HELPERS
// ============================================================================
const firebaseConfig = JSON.parse(
  typeof __firebase_config !== 'undefined' ? __firebase_config : '{}'
);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'skill-swap-app';

const pubCol = (name) => collection(db, 'artifacts', appId, 'public', 'data', name);
const pubDoc = (name, id) => doc(db, 'artifacts', appId, 'public', 'data', name, id);

// ============================================================================
// 2. CONSTANTS, REAL-DATA VALIDATORS & CHILD-SAFETY MODERATION
// ============================================================================
const DEFAULT_CATEGORIES = [
  'Music & Audio',
  'Academics & STEM',
  'Coding & Tech',
  'Languages & Speaking',
  'Art & Design',
  'Performing Arts',
  'Games & Strategy',
  'Photography & Video',
  'Life Skills'
];

const EXPERIENCE_LEVELS = ['Beginner', 'Intermediate', 'Advanced'];
const DAYS_OF_WEEK = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
const AVATAR_COLORS = [
  'from-indigo-500 to-violet-600',
  'from-emerald-500 to-teal-600',
  'from-rose-500 to-pink-600',
  'from-amber-500 to-orange-600',
  'from-sky-500 to-blue-600',
  'from-fuchsia-500 to-purple-600'
];

// Recognized real schools, boards, colleges & universities for autocomplete & verification
const KNOWN_REAL_INSTITUTIONS = [
  'Delhi Public School (DPS)',
  'Kendriya Vidyalaya (KV)',
  'Jawahar Navodaya Vidyalaya (JNV)',
  'DAV Public School',
  'Ryan International School',
  'Army Public School',
  'Amity International School',
  "St. Xavier's High School",
  "St. Xavier's College",
  'National Public School (NPS)',
  'Modern School, Barakhamba Road',
  'Sanskriti School, New Delhi',
  'The Doon School, Dehradun',
  'La Martiniere College',
  'Bharatiya Vidya Bhavan',
  'Podar International School',
  'City Montessori School (CMS)',
  'Bishop Cotton School',
  'Loyola High School',
  'Carmel Convent School',
  'Springdales School',
  'Bal Bharati Public School',
  'Apeejay School',
  'Don Bosco High School',
  'IIT Delhi',
  'IIT Bombay',
  'IIT Madras',
  'University of Delhi (DU)',
  'University of Mumbai',
  'Christ University, Bengaluru',
  'Manipal Institute of Technology',
  'BITS Pilani',
  'NIT Trichy'
];

const MAJOR_CITIES = [
  'New Delhi', 'Delhi', 'Mumbai', 'Bengaluru', 'Hyderabad', 'Chennai',
  'Kolkata', 'Pune', 'Ahmedabad', 'Jaipur', 'Lucknow', 'Chandigarh',
  'Noida', 'Gurugram', 'Ghaziabad', 'Indore', 'Bhopal', 'Patna',
  'Kochi', 'Dehradun', 'Varanasi', 'Nagpur', 'Surat', 'Coimbatore'
];

// Deterministic credential hash
const simpleHash = (str) => {
  let hash = 0;
  for (let i = 0; i < str.length; i++) {
    hash = (hash << 5) - hash + str.charCodeAt(i);
    hash |= 0;
  }
  return `h_${Math.abs(hash).toString(36)}`;
};

// Detect keyboard mash, repeated characters, or fake placeholder text
const isGibberishOrFakeText = (text) => {
  const clean = text.trim().toLowerCase();
  if (!clean) return true;

  // Repeated characters like "aaaa", "xxxx", "1111"
  if (/(.)\1{3,}/.test(clean)) return true;

  // Common keyboard smash patterns & dummy placeholders
  const junkPatterns = [
    'qwerty', 'asdf', 'zxcv', 'hjkl', 'qazwsx', '1234', 'abcd',
    'test', 'fake', 'demo', 'dummy', 'sample', 'random', 'none',
    'null', 'undefined', 'idk', 'nothing', 'bakwas', 'pagal',
    'kuch bhi', 'kuchbhi', 'faltu', 'blah', 'xyz', 'abc', 'user',
    'admin', 'no school', 'noschool', 'my school', 'your school', 'na', 'n/a'
  ];

  const words = clean.split(/[\s,.-]+/).filter(Boolean);
  for (const w of words) {
    if (junkPatterns.includes(w)) return true;
    // Check if a long alphabetic word has zero vowels (e.g. "bcdfghjkl")
    if (w.length >= 5 && /^[a-z]+$/.test(w) && !/[aeiouy]/.test(w)) {
      return true;
    }
    // Check excessive consonant clusters (5+ consonants in a row)
    if (/[bcdfghjklmnpqrstvwxyz]{5,}/.test(w)) {
      return true;
    }
  }
  return false;
};

// Strict Full Name Validator
const validateFullName = (name) => {
  const trimmed = (name || '').trim();
  if (trimmed.length < 4) {
    return { valid: false, error: 'Please enter your real full name (at least 4 characters).' };
  }
  if (!/^[a-zA-Z\s.'-]+$/.test(trimmed)) {
    return { valid: false, error: 'Full name can only contain real letters and spaces (no numbers or symbols).' };
  }
  const parts = trimmed.split(/\s+/).filter(Boolean);
  if (parts.length < 2 || parts[0].length < 2 || parts[1].length < 2) {
    return { valid: false, error: 'Please enter both your First Name and Last Name (e.g., Aarav Sharma).' };
  }
  if (isGibberishOrFakeText(trimmed)) {
    return { valid: false, error: 'Please enter a genuine full name—random or dummy names are not allowed.' };
  }
  return { valid: true, error: '' };
};

// Strict Username Validator
const validateUsername = (username, existingProfiles = []) => {
  const trimmed = (username || '').trim().toLowerCase();
  if (trimmed.length < 4 || trimmed.length > 20) {
    return { valid: false, error: 'Username must be 4 to 20 characters long.' };
  }
  if (!/^[a-z][a-z0-9_]*$/.test(trimmed)) {
    return { valid: false, error: 'Username must start with a letter and use only letters, numbers, or underscores.' };
  }
  if (isGibberishOrFakeText(trimmed)) {
    return { valid: false, error: 'Please choose a meaningful username (avoid random characters or test words).' };
  }
  if (existingProfiles.some((p) => (p.username || '').toLowerCase() === trimmed)) {
    return { valid: false, error: 'This username is already taken. Please choose another.' };
  }
  return { valid: true, error: '' };
};

// Strict Email Validator
const validateEmailAddress = (email, existingProfiles = []) => {
  const trimmed = (email || '').trim().toLowerCase();
  const emailRegex = /^[a-z0-9._%+-]{3,}@[a-z0-9.-]{2,}\.[a-z]{2,}$/;
  if (!emailRegex.test(trimmed)) {
    return { valid: false, error: 'Enter a valid email address (e.g., student@gmail.com or name@school.edu).' };
  }
  const [localPart, domainPart] = trimmed.split('@');
  const blockedDomains = ['example.com', 'test.com', 'fake.com', 'mailinator.com', 'tempmail.com', 'asdf.com', 'abc.com', 'xyz.com'];
  if (blockedDomains.includes(domainPart) || isGibberishOrFakeText(localPart)) {
    return { valid: false, error: 'Please use a real personal or school email address (disposable/fake emails are blocked).' };
  }
  if (existingProfiles.some((p) => (p.email || '').toLowerCase() === trimmed)) {
    return { valid: false, error: 'An account with this email already exists. Please log in instead.' };
  }
  return { valid: true, error: '' };
};

// Strict City Validator
const validateCityName = (city) => {
  const trimmed = (city || '').trim();
  if (trimmed.length < 3 || !/^[a-zA-Z\s.-]+$/.test(trimmed)) {
    return { valid: false, error: 'Enter a valid city name using letters only (e.g., Delhi, Mumbai, Bengaluru).' };
  }
  if (isGibberishOrFakeText(trimmed)) {
    return { valid: false, error: 'Invalid city name. Please enter your real city.' };
  }
  return { valid: true, error: '' };
};

// Strict Educational Institution / School Name Validator
const validateSchoolName = (school) => {
  const trimmed = (school || '').trim();
  if (!trimmed) {
    return { valid: false, error: 'School or College name is required.' };
  }
  if (trimmed.length < 6) {
    return {
      valid: false,
      error: 'Invalid School Name: Too short. Please enter your full official School, College, or University name.'
    };
  }
  if (!/^[a-zA-Z0-9\s.,'&()-]+$/.test(trimmed)) {
    return {
      valid: false,
      error: 'Invalid School Name: Contains invalid symbols. Enter your real institution name.'
    };
  }
  // Reject pure numbers or mostly numbers
  const lettersCount = (trimmed.match(/[a-zA-Z]/g) || []).length;
  if (lettersCount < 5) {
    return {
      valid: false,
      error: 'Invalid School Name: Please enter a real school or college name, not numbers.'
    };
  }
  // Check against gibberish / fake phrases
  if (isGibberishOrFakeText(trimmed)) {
    return {
      valid: false,
      error: 'Invalid School Name: This looks like a fake or random entry. Please enter your real School, College, or University name (e.g., Delhi Public School, Kendriya Vidyalaya, St. Xavier’s College).'
    };
  }

  // Check if it matches a known institution OR contains recognized educational keywords + realistic name
  const lower = trimmed.toLowerCase();
  const matchesKnown = KNOWN_REAL_INSTITUTIONS.some(
    (inst) => lower.includes(inst.toLowerCase().split('(')[0].trim()) || inst.toLowerCase().includes(lower)
  );
  const eduKeywords = [
    'school', 'vidyalaya', 'academy', 'college', 'university', 'institute',
    'institution', 'public', 'convent', 'high', 'secondary', 'senior',
    'international', 'national', 'modern', 'vidya', 'bhavan', 'polytechnic',
    'iit', 'nit', 'iiit', 'dps', 'dav', 'kv', 'jnv', 'cms', 'nps', 'aps', 'st.', 'saint', 'shri', 'smt'
  ];
  const hasEduKeyword = eduKeywords.some((kw) => new RegExp(`\\b${kw.replace('.', '\\.')}\\b`, 'i').test(lower));
  const words = trimmed.split(/\s+/).filter(Boolean);

  if (!matchesKnown && (!hasEduKeyword || words.length < 2)) {
    return {
      valid: false,
      error: 'Invalid School Name: Please enter your complete official School/College name (must include institution type like School, Vidyalaya, Academy, College, or University).'
    };
  }

  return { valid: true, error: '' };
};

// Child-safety content moderation filter for in-app messages
const moderateMessageContent = (text) => {
  const phoneRegex = /(\+?\d[\d\s-]{7,}\d)/;
  const emailRegex = /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/;
  const unsafeKeywords = [
    'meet alone', 'home address', 'whatsapp', 'telegram', 'snapchat',
    'instagram id', 'send money directly', 'upi id'
  ];
  const lower = text.toLowerCase();

  if (phoneRegex.test(text)) {
    return { safe: false, reason: 'Sharing phone numbers is blocked for student safety.' };
  }
  if (emailRegex.test(text)) {
    return { safe: false, reason: 'Sharing personal email addresses in chat is blocked for privacy.' };
  }
  const found = unsafeKeywords.find((kw) => lower.includes(kw));
  if (found) {
    return { safe: false, reason: `Message flagged by safety moderation ("${found}" is not permitted).` };
  }
  return { safe: true, reason: '' };
};

const calculateProfileCompletion = (profile) => {
  if (!profile) return 0;
  let score = 0;
  if (profile.fullName) score += 15;
  if (profile.city) score += 10;
  if (profile.school) score += 10;
  if (profile.bio && profile.bio.trim().length >= 15) score += 15;
  if (profile.skillsKnown && profile.skillsKnown.length > 0) score += 20;
  if (profile.skillsWanted && profile.skillsWanted.length > 0) score += 15;
  if (profile.availability?.days?.length > 0) score += 15;
  return Math.min(100, score);
};

const formatDate = (iso) => {
  if (!iso) return '';
  try {
    return new Date(iso).toLocaleDateString('en-IN', { day: 'numeric', month: 'short', year: 'numeric' });
  } catch {
    return iso;
  }
};

// Smart Skill Matching Algorithm
const computeSkillMatches = (currentUser, allProfiles) => {
  if (!currentUser) return { mutualMatches: [], oneWayMatches: [] };
  const myWanted = (currentUser.skillsWanted || []).map((s) => s.name.toLowerCase().trim());

  const mutualMatches = [];
  const oneWayMatches = [];

  allProfiles.forEach((other) => {
    if (other.id === currentUser.id || other.status !== 'active' || other.role === 'admin') return;
    if ((currentUser.blockedUsers || []).includes(other.id)) return;
    if ((other.blockedUsers || []).includes(currentUser.id)) return;

    const theirKnown = other.skillsKnown || [];
    const theirWanted = other.skillsWanted || [];

    const theyTeachMe = theirKnown.filter((sk) =>
      myWanted.some((w) => sk.name.toLowerCase().includes(w) || w.includes(sk.name.toLowerCase()))
    );
    const iTeachThem = (currentUser.skillsKnown || []).filter((sk) =>
      theirWanted.some(
        (w) =>
          sk.name.toLowerCase().includes(w.name.toLowerCase()) ||
          w.name.toLowerCase().includes(sk.name.toLowerCase())
      )
    );

    const overlapDays = (currentUser.availability?.days || []).filter((d) =>
      (other.availability?.days || []).includes(d)
    );

    const theyOfferSwap = theyTeachMe.some((s) => s.offersSwap !== false);
    const iOfferSwap = iTeachThem.some((s) => s.offersSwap !== false);

    if (theyTeachMe.length > 0 && iTeachThem.length > 0 && theyOfferSwap && iOfferSwap) {
      mutualMatches.push({
        student: other,
        theyTeachMe,
        iTeachThem,
        overlapDays,
        matchScore: 90 + Math.min(10, overlapDays.length * 3)
      });
    } else if (theyTeachMe.length > 0) {
      const paidOptions = theyTeachMe.filter((s) => s.offersPaid && Number(s.paidRate) > 0);
      oneWayMatches.push({
        student: other,
        theyTeachMe,
        paidOptions,
        overlapDays,
        matchScore: 70 + Math.min(15, overlapDays.length * 3)
      });
    }
  });

  mutualMatches.sort((a, b) => b.matchScore - a.matchScore);
  oneWayMatches.sort((a, b) => b.matchScore - a.matchScore);
  return { mutualMatches, oneWayMatches };
};

// ============================================================================
// 3. REUSABLE UI COMPONENTS
// ============================================================================
const Avatar = ({ profile, size = 'md' }) => {
  const dims =
    size === 'sm'
      ? 'w-9 h-9 text-xs'
      : size === 'lg'
      ? 'w-16 h-16 text-xl'
      : size === 'xl'
      ? 'w-20 h-20 text-2xl'
      : 'w-11 h-11 text-sm';
  const initials =
    profile?.avatarInitials ||
    (profile?.fullName || 'ST')
      .split(' ')
      .map((n) => n[0])
      .join('')
      .slice(0, 2)
      .toUpperCase();
  const gradient = profile?.avatarColor || AVATAR_COLORS[0];

  return (
    <div
      className={`${dims} rounded-2xl bg-gradient-to-br ${gradient} text-white font-bold flex items-center justify-center shadow-md shrink-0 select-none`}
    >
      {initials}
    </div>
  );
};

const Badge = ({ children, variant = 'indigo' }) => {
  const styles = {
    indigo: 'bg-indigo-100 text-indigo-700 dark:bg-indigo-900/50 dark:text-indigo-300',
    emerald: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50 dark:text-emerald-300',
    amber: 'bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300',
    rose: 'bg-rose-100 text-rose-700 dark:bg-rose-900/50 dark:text-rose-300',
    slate: 'bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300',
    violet: 'bg-violet-100 text-violet-700 dark:bg-violet-900/50 dark:text-violet-300'
  };
  return (
    <span className={`inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold ${styles[variant] || styles.indigo}`}>
      {children}
    </span>
  );
};

const Modal = ({ isOpen, onClose, title, children, maxWidth = 'max-w-lg' }) => {
  if (!isOpen) return null;
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/60 backdrop-blur-sm">
      <div className={`w-full ${maxWidth} bg-white dark:bg-slate-900 rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden max-h-[90vh] flex flex-col`}>
        <div className="flex items-center justify-between px-6 py-4 border-b border-slate-200 dark:border-slate-800">
          <h3 className="text-lg font-bold text-slate-900 dark:text-white">{title}</h3>
          <button
            onClick={onClose}
            className="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition"
          >
            <X className="w-5 h-5" />
          </button>
        </div>
        <div className="p-6 overflow-y-auto">{children}</div>
      </div>
    </div>
  );
};

// ============================================================================
// 4. MAIN APPLICATION COMPONENT
// ============================================================================
export default function App() {
  // --- Auth & Navigation State ---
  const [firebaseUser, setFirebaseUser] = useState(null);
  const [currentUserId, setCurrentUserId] = useState(null);
  const [page, setPage] = useState('landing');
  const [selectedStudentId, setSelectedStudentId] = useState(null);
  const [darkMode, setDarkMode] = useState(false);
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [toast, setToast] = useState(null);

  // --- Live Firestore Collections State ---
  const [profiles, setProfiles] = useState([]);
  const [connections, setConnections] = useState([]);
  const [messages, setMessages] = useState([]);
  const [sessions, setSessions] = useState([]);
  const [transactions, setTransactions] = useState([]);
  const [reviews, setReviews] = useState([]);
  const [notifications, setNotifications] = useState([]);
  const [reports, setReports] = useState([]);
  const [platformConfig, setPlatformConfig] = useState({
    registrationFee: 0,
    freeRegistrationEnabled: true,
    commissionPercent: 10,
    categories: DEFAULT_CATEGORIES,
    testModeEnabled: true,
    requireGuardianUnder18: true
  });

  // --- Modals State ---
  const [sessionModalTarget, setSessionModalTarget] = useState(null);
  const [reviewModalSession, setReviewModalSession] = useState(null);
  const [reportModalTarget, setReportModalTarget] = useState(null);
  const [checkoutSession, setCheckoutSession] = useState(null);

  // --- Persistent Login State ---
  const [loginEmail, setLoginEmail] = useState('');
  const [loginPassword, setLoginPassword] = useState('');
  const [loginError, setLoginError] = useState('');
  const [forgotMode, setForgotMode] = useState(false);
  const [resetEmail, setResetEmail] = useState('');
  const [resetNewPassword, setResetNewPassword] = useState('');
  const [adminTab, setAdminTab] = useState('overview');

  // --- Persistent Registration Form State ---
  const [regForm, setRegForm] = useState({
    fullName: '',
    username: '',
    email: '',
    password: '',
    age: '16',
    city: '',
    school: '',
    showSchoolPublicly: true,
    bio: '',
    guardianName: '',
    guardianContact: '',
    guardianConsentChecked: false
  });
  const [regErrors, setRegErrors] = useState({});

  const showToast = (message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 4500);
  };

  // --- RULE 3: Authenticate Firebase FIRST in useEffect([]) ---
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error('Firebase auth init error:', err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (user) => {
      setFirebaseUser(user);
    });
    return () => unsubscribe();
  }, []);

  // --- Subscribe to Firestore Collections AFTER Auth ---
  useEffect(() => {
    if (!firebaseUser) return;
    const handleErr = (name) => (err) => console.error(`Firestore listener (${name}):`, err);

    const unsubs = [
      onSnapshot(pubCol('profiles'), (snap) => {
        const docs = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
        setProfiles((prev) => {
          // Preserve locally injected admin/user if snapshot hasn't synced yet
          const ids = new Set(docs.map((d) => d.id));
          const localOnly = prev.filter((p) => !ids.has(p.id));
          return [...docs, ...localOnly];
        });
      }, handleErr('profiles')),

      onSnapshot(pubCol('connections'), (snap) => {
        setConnections(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('connections')),

      onSnapshot(pubCol('messages'), (snap) => {
        setMessages(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('messages')),

      onSnapshot(pubCol('sessions'), (snap) => {
        setSessions(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('sessions')),

      onSnapshot(pubCol('transactions'), (snap) => {
        setTransactions(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('transactions')),

      onSnapshot(pubCol('reviews'), (snap) => {
        setReviews(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('reviews')),

      onSnapshot(pubCol('notifications'), (snap) => {
        setNotifications(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('notifications')),

      onSnapshot(pubCol('reports'), (snap) => {
        setReports(snap.docs.map((d) => ({ id: d.id, ...d.data() })));
      }, handleErr('reports')),

      onSnapshot(pubDoc('platform_config', 'settings'), (snap) => {
        if (snap.exists()) {
          setPlatformConfig((prev) => ({ ...prev, ...snap.data() }));
        }
      }, handleErr('platform_config'))
    ];

    return () => unsubs.forEach((u) => u());
  }, [firebaseUser]);

  // Derived Current User Profile
  const currentUser = useMemo(
    () => profiles.find((p) => p.id === currentUserId) || null,
    [profiles, currentUserId]
  );

  // Derived Smart Skill Matches
  const { mutualMatches, oneWayMatches } = useMemo(
    () => computeSkillMatches(currentUser, profiles),
    [currentUser, profiles]
  );

  // Derived User Notifications
  const myNotifications = useMemo(() => {
    if (!currentUser) return [];
    return notifications
      .filter((n) => n.userId === currentUser.id)
      .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
  }, [notifications, currentUser]);

  const unreadNotifCount = useMemo(
    () => myNotifications.filter((n) => !n.read).length,
    [myNotifications]
  );

  const sendNotification = async (userId, type, title, message, linkPage = 'dashboard') => {
    if (!firebaseUser || !userId) return;
    try {
      await addDoc(pubCol('notifications'), {
        userId,
        type,
        title,
        message,
        read: false,
        linkPage,
        createdAt: new Date().toISOString()
      });
    } catch (err) {
      console.error('Notification error:', err);
    }
  };

  // Build Default Admin Profile Object
  const buildAdminProfile = () => ({
    id: 'admin_platform',
    fullName: 'Platform Admin',
    username: 'admin',
    email: 'admin@skillswap.edu',
    passwordHash: simpleHash('admin123'),
    age: 26,
    isMinor: false,
    guardianName: '',
    guardianContact: '',
    guardianApproved: true,
    emailVerified: true,
    city: 'New Delhi',
    school: 'Skill Swap Trust & Safety Board',
    showSchoolPublicly: false,
    bio: 'Platform Administrator overseeing student safety, moderation, and configuration.',
    avatarColor: AVATAR_COLORS[5],
    avatarInitials: 'PA',
    role: 'admin',
    status: 'active',
    blockedUsers: [],
    skillsKnown: [],
    skillsWanted: [],
    availability: { days: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'], timeSlot: '9:00 AM - 6:00 PM', duration: '30 mins', mode: 'Online' },
    createdAt: new Date(Date.now() - 86400000 * 10).toISOString()
  });

  // Reliable Admin Login Handler (works whether seeded or not, via button or credentials)
  const loginAsAdminNow = async () => {
    let adminUser = profiles.find((p) => p.role === 'admin' || p.id === 'admin_platform');
    if (!adminUser) {
      adminUser = buildAdminProfile();
      setProfiles((prev) => (prev.some((p) => p.id === adminUser.id) ? prev : [...prev, adminUser]));
      if (firebaseUser) {
        try {
          await setDoc(pubDoc('profiles', adminUser.id), adminUser);
        } catch (err) {
          console.error('Admin sync warning:', err);
        }
      }
    }
    setCurrentUserId(adminUser.id);
    setLoginError('');
    setPage('admin');
    showToast('Logged in as Platform Admin!');
  };

  // Seed Starter Community
  const seedStarterCommunity = async () => {
    const adminProfile = buildAdminProfile();
    const starterProfiles = [
      {
        id: 'student_aarav',
        fullName: 'Aarav Sharma',
        username: 'aarav_guitar',
        email: 'aarav@skillswap.edu',
        passwordHash: simpleHash('Password@123'),
        age: 16,
        isMinor: true,
        guardianName: 'Rajesh Sharma',
        guardianContact: '9876543210',
        guardianApproved: true,
        emailVerified: true,
        city: 'Delhi',
        school: 'Delhi Public School (DPS), R.K. Puram',
        showSchoolPublicly: true,
        bio: 'Acoustic guitarist for 5 years and aspiring competitive programmer. Looking to swap guitar lessons for high school Mathematics!',
        avatarColor: AVATAR_COLORS[0],
        avatarInitials: 'AS',
        role: 'student',
        status: 'active',
        blockedUsers: [],
        skillsKnown: [
          {
            id: 'sk_1',
            name: 'Guitar',
            category: 'Music & Audio',
            level: 'Advanced',
            description: 'Acoustic fingerstyle, chords, strumming patterns, and Hindi/English songs.',
            qualification: 'Trinity Grade 5 Acoustic Guitar',
            portfolio: 'https://portfolio.example/aarav-guitar',
            offersSwap: true,
            offersPaid: true,
            paidRate: 250
          },
          {
            id: 'sk_2',
            name: 'Chess',
            category: 'Games & Strategy',
            level: 'Intermediate',
            description: 'Opening principles, tactical puzzles, and endgame strategy.',
            qualification: 'Inter-school Chess Runner-up',
            portfolio: '',
            offersSwap: true,
            offersPaid: false,
            paidRate: 0
          }
        ],
        skillsWanted: [
          { id: 'sw_1', name: 'Mathematics', category: 'Academics & STEM', targetLevel: 'Intermediate' },
          { id: 'sw_2', name: 'Coding', category: 'Coding & Tech', targetLevel: 'Beginner' }
        ],
        availability: {
          days: ['Tue', 'Thu', 'Sat'],
          timeSlot: '5:00 PM - 7:00 PM',
          duration: '45 mins',
          mode: 'Online'
        },
        createdAt: new Date(Date.now() - 86400000 * 7).toISOString()
      },
      {
        id: 'student_meera',
        fullName: 'Meera Nair',
        username: 'meera_maths',
        email: 'meera@skillswap.edu',
        passwordHash: simpleHash('Password@123'),
        age: 17,
        isMinor: true,
        guardianName: 'Lakshmi Nair',
        guardianContact: '9876501234',
        guardianApproved: true,
        emailVerified: true,
        city: 'Bengaluru',
        school: 'National Public School (NPS), Indiranagar',
        showSchoolPublicly: true,
        bio: 'Math Olympiad finalist and Python enthusiast. I would love to learn Guitar and Photography through skill exchange!',
        avatarColor: AVATAR_COLORS[1],
        avatarInitials: 'MN',
        role: 'student',
        status: 'active',
        blockedUsers: [],
        skillsKnown: [
          {
            id: 'sk_3',
            name: 'Mathematics',
            category: 'Academics & STEM',
            level: 'Advanced',
            description: 'Algebra, Calculus, Trigonometry, and Olympiad problem solving.',
            qualification: 'Regional Math Olympiad Qualifier',
            portfolio: '',
            offersSwap: true,
            offersPaid: true,
            paidRate: 200
          },
          {
            id: 'sk_4',
            name: 'Coding',
            category: 'Coding & Tech',
            level: 'Intermediate',
            description: 'Python fundamentals, web development basics, and logic building.',
            qualification: 'CBSE CS Topper',
            portfolio: 'https://github.com/meera-demo',
            offersSwap: true,
            offersPaid: true,
            paidRate: 300
          }
        ],
        skillsWanted: [
          { id: 'sw_3', name: 'Guitar', category: 'Music & Audio', targetLevel: 'Beginner' },
          { id: 'sw_4', name: 'Photography', category: 'Photography & Video', targetLevel: 'Beginner' }
        ],
        availability: {
          days: ['Tue', 'Thu', 'Sat', 'Sun'],
          timeSlot: '5:30 PM - 7:30 PM',
          duration: '60 mins',
          mode: 'Online'
        },
        createdAt: new Date(Date.now() - 86400000 * 5).toISOString()
      },
      {
        id: 'student_kabir',
        fullName: 'Kabir Verma',
        username: 'kabir_lens',
        email: 'kabir@skillswap.edu',
        passwordHash: simpleHash('Password@123'),
        age: 19,
        isMinor: false,
        guardianName: '',
        guardianContact: '',
        guardianApproved: true,
        emailVerified: true,
        city: 'Mumbai',
        school: "St. Xavier's College, Mumbai",
        showSchoolPublicly: true,
        bio: 'Visual storyteller teaching Photography & Video Editing. Looking to improve my Public Speaking and Coding.',
        avatarColor: AVATAR_COLORS[3],
        avatarInitials: 'KV',
        role: 'student',
        status: 'active',
        blockedUsers: [],
        skillsKnown: [
          {
            id: 'sk_5',
            name: 'Photography',
            category: 'Photography & Video',
            level: 'Advanced',
            description: 'Composition, lighting, mobile & DSLR portrait photography.',
            qualification: 'College Media Club Lead',
            portfolio: 'https://behance.net/kabir-demo',
            offersSwap: true,
            offersPaid: true,
            paidRate: 350
          },
          {
            id: 'sk_6',
            name: 'Video Editing',
            category: 'Photography & Video',
            level: 'Intermediate',
            description: 'Storyboarding, color grading, and short-form video editing.',
            qualification: 'Freelance Student Editor',
            portfolio: '',
            offersSwap: true,
            offersPaid: true,
            paidRate: 300
          }
        ],
        skillsWanted: [
          { id: 'sw_5', name: 'Public Speaking', category: 'Languages & Speaking', targetLevel: 'Intermediate' },
          { id: 'sw_6', name: 'Coding', category: 'Coding & Tech', targetLevel: 'Beginner' }
        ],
        availability: {
          days: ['Mon', 'Wed', 'Sat'],
          timeSlot: '6:00 PM - 8:00 PM',
          duration: '45 mins',
          mode: 'Online'
        },
        createdAt: new Date(Date.now() - 86400000 * 3).toISOString()
      },
      adminProfile
    ];

    setProfiles((prev) => {
      const existingIds = new Set(prev.map((p) => p.id));
      const additions = starterProfiles.filter((p) => !existingIds.has(p.id));
      return [...prev, ...additions];
    });

    if (firebaseUser) {
      try {
        for (const p of starterProfiles) {
          await setDoc(pubDoc('profiles', p.id), p);
        }
        await setDoc(pubDoc('platform_config', 'settings'), platformConfig);
      } catch (err) {
        console.error('Seed sync error:', err);
      }
    }
    showToast('Starter community & Admin account ready! Use 1-Click Login on the Login screen.');
  };

  // --- Core Actions ---
  const handleSendConnection = async (targetProfile, matchType = 'swap', note = '') => {
    if (!currentUser || !firebaseUser) return;
    const existing = connections.find(
      (c) =>
        (c.fromId === currentUser.id && c.toId === targetProfile.id) ||
        (c.fromId === targetProfile.id && c.toId === currentUser.id)
    );
    if (existing) {
      showToast('A connection request already exists with this student.', 'info');
      return;
    }

    const requiresGuardian = currentUser.isMinor && !currentUser.guardianApproved;
    const status = requiresGuardian ? 'pending_guardian' : 'pending';

    try {
      await addDoc(pubCol('connections'), {
        fromId: currentUser.id,
        toId: targetProfile.id,
        status,
        matchType,
        note: note || `Hi ${targetProfile.fullName}, I'd love to connect for ${matchType === 'swap' ? 'a Skill Exchange' : 'Learning'}!`,
        createdAt: new Date().toISOString()
      });

      await sendNotification(
        targetProfile.id,
        'connection',
        'New Connection Request',
        `${currentUser.fullName} wants to connect with you for ${matchType === 'swap' ? 'Skill Exchange' : 'Paid Learning'}.`,
        'messages'
      );

      showToast(
        requiresGuardian
          ? 'Connection created! Waiting for Guardian Approval in Settings.'
          : `Connection request sent to ${targetProfile.fullName}!`
      );
    } catch (err) {
      console.error(err);
      showToast('Could not send connection request.', 'error');
    }
  };

  const handleUpdateConnectionStatus = async (conn, newStatus) => {
    if (!firebaseUser) return;
    try {
      await updateDoc(pubDoc('connections', conn.id), { status: newStatus });
      const otherId = conn.fromId === currentUser.id ? conn.toId : conn.fromId;
      if (newStatus === 'accepted') {
        await sendNotification(
          otherId,
          'connection_accepted',
          'Connection Accepted!',
          `${currentUser.fullName} accepted your connection request. You can now chat safely!`,
          'messages'
        );
      }
      showToast(`Connection ${newStatus}.`);
    } catch (err) {
      console.error(err);
      showToast('Failed to update connection.', 'error');
    }
  };

  const handleBlockUser = async (targetUserId) => {
    if (!currentUser || !firebaseUser) return;
    const updatedBlocked = Array.from(new Set([...(currentUser.blockedUsers || []), targetUserId]));
    try {
      await updateDoc(pubDoc('profiles', currentUser.id), { blockedUsers: updatedBlocked });
      showToast('User has been blocked for your safety.');
      if (page === 'student-detail') setPage('explore');
    } catch (err) {
      console.error(err);
      showToast('Failed to block user.', 'error');
    }
  };

  const navigate = (targetPage, studentId = null) => {
    if (studentId) setSelectedStudentId(studentId);
    setPage(targetPage);
    setMobileMenuOpen(false);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const handleLogout = () => {
    setCurrentUserId(null);
    setPage('landing');
    showToast('You have been securely logged out.');
  };

  // ============================================================================
  // 5. PAGES & VIEWS
  // ============================================================================

  // --- PAGE 1: LANDING PAGE ---
  const renderLandingPage = () => {
    const activeStudents = profiles.filter((p) => p.role === 'student' && p.status === 'active').length;
    const totalSkills = profiles.reduce((acc, p) => acc + (p.skillsKnown?.length || 0), 0);
    const totalSwaps = sessions.filter((s) => s.method === 'swap').length;

    return (
      <div className="min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100">
        <header className="sticky top-0 z-30 bg-white/80 dark:bg-slate-900/80 backdrop-blur-md border-b border-slate-200 dark:border-slate-800">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div className="flex items-center gap-2.5 cursor-pointer" onClick={() => navigate('landing')}>
              <div className="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 flex items-center justify-center text-white shadow-lg">
                <Sparkles className="w-5 h-5" />
              </div>
              <div>
                <span className="text-xl font-extrabold tracking-tight bg-gradient-to-r from-indigo-600 to-violet-600 bg-clip-text text-transparent">
                  Skill Swap
                </span>
                <span className="hidden sm:block text-[10px] font-semibold uppercase tracking-wider text-slate-500">
                  Student Skill Exchange
                </span>
              </div>
            </div>

            <div className="flex items-center gap-2 sm:gap-3">
              <button
                onClick={() => setDarkMode(!darkMode)}
                className="p-2 rounded-xl text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition"
                aria-label="Toggle theme"
              >
                {darkMode ? <Sun className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
              </button>
              {currentUser ? (
                <button
                  onClick={() => navigate(currentUser.role === 'admin' ? 'admin' : 'dashboard')}
                  className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-md transition"
                >
                  Open Dashboard
                </button>
              ) : (
                <>
                  <button
                    onClick={() => navigate('login')}
                    className="px-4 py-2 rounded-xl text-sm font-semibold text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 transition"
                  >
                    Log In
                  </button>
                  <button
                    onClick={() => navigate('register')}
                    className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-md transition"
                  >
                    Join Free
                  </button>
                </>
              )}
            </div>
          </div>
        </header>

        <section className="pt-14 pb-20 sm:pt-20 sm:pb-24">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <div className="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-indigo-50 dark:bg-indigo-950/60 border border-indigo-200 dark:border-indigo-800 text-indigo-700 dark:text-indigo-300 text-xs font-bold mb-6">
              <ShieldCheck className="w-4 h-4" />
              Verified School &amp; Student Community • Guardian-Approved Safety
            </div>
            <h1 className="text-4xl sm:text-6xl font-black tracking-tight max-w-4xl mx-auto leading-tight">
              Teach What You Know.{' '}
              <span className="bg-gradient-to-r from-indigo-600 via-violet-600 to-emerald-500 bg-clip-text text-transparent">
                Learn What You Love.
              </span>
            </h1>
            <p className="mt-6 text-lg sm:text-xl text-slate-600 dark:text-slate-400 max-w-2xl mx-auto">
              Connect with verified students to swap skills for free—like teaching Guitar in exchange for Mathematics—or book affordable, guardian-approved paid sessions.
            </p>
            <div className="mt-10 flex flex-wrap items-center justify-center gap-4">
              <button
                onClick={() => navigate('register')}
                className="px-7 py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-bold shadow-xl flex items-center gap-2 transition"
              >
                Register Student Account <ArrowRight className="w-5 h-5" />
              </button>
              <button
                onClick={() => navigate('login')}
                className="px-7 py-3.5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:border-indigo-400 font-bold shadow-sm transition"
              >
                Sign In / Admin Login
              </button>
              {profiles.filter((p) => p.role === 'student').length === 0 && (
                <button
                  onClick={seedStarterCommunity}
                  className="px-6 py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold shadow-lg flex items-center gap-2 transition"
                >
                  <Zap className="w-4 h-4" /> Load Sample Students &amp; Admin
                </button>
              )}
            </div>

            <div className="mt-16 grid grid-cols-1 sm:grid-cols-3 gap-6 max-w-3xl mx-auto">
              <div className="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                <div className="text-3xl font-black text-indigo-600">{activeStudents}</div>
                <div className="text-sm font-medium text-slate-500 mt-1">Verified Students</div>
              </div>
              <div className="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                <div className="text-3xl font-black text-emerald-600">{totalSkills}</div>
                <div className="text-sm font-medium text-slate-500 mt-1">Skills Shared</div>
              </div>
              <div className="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                <div className="text-3xl font-black text-violet-600">{totalSwaps}</div>
                <div className="text-sm font-medium text-slate-500 mt-1">Skill Exchanges Scheduled</div>
              </div>
            </div>
          </div>
        </section>

        <section className="py-16 bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 className="text-3xl font-extrabold text-center mb-12">Two Flexible Learning Modes</h2>
            <div className="grid md:grid-cols-2 gap-8">
              <div className="p-8 rounded-3xl bg-gradient-to-br from-emerald-50 to-teal-50 dark:from-emerald-950/30 dark:to-teal-950/30 border border-emerald-200 dark:border-emerald-800/60">
                <div className="w-12 h-12 rounded-2xl bg-emerald-600 text-white flex items-center justify-center mb-5 shadow-md">
                  <HeartHandshake className="w-6 h-6" />
                </div>
                <h3 className="text-2xl font-bold mb-3">A. Free Skill Exchange</h3>
                <p className="text-slate-600 dark:text-slate-300 mb-4">
                  Our Smart Matching Engine pairs students with complementary skills. Teach Guitar to someone who teaches you Mathematics—₹0 cost, 100% mutual growth.
                </p>
                <ul className="space-y-2 text-sm font-medium text-emerald-800 dark:text-emerald-300">
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Automatic "Perfect Skill Match" detection</li>
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Availability overlap matching</li>
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Safe, moderated in-app messaging</li>
                </ul>
              </div>

              <div className="p-8 rounded-3xl bg-gradient-to-br from-indigo-50 to-violet-50 dark:from-indigo-950/30 dark:to-violet-950/30 border border-indigo-200 dark:border-indigo-800/60">
                <div className="w-12 h-12 rounded-2xl bg-indigo-600 text-white flex items-center justify-center mb-5 shadow-md">
                  <IndianRupee className="w-6 h-6" />
                </div>
                <h3 className="text-2xl font-bold mb-3">B. Paid Learning Sessions</h3>
                <p className="text-slate-600 dark:text-slate-300 mb-4">
                  Want to learn a skill without offering one in return? Book transparent, affordable sessions with verified student mentors.
                </p>
                <ul className="space-y-2 text-sm font-medium text-indigo-800 dark:text-indigo-300">
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Transparent pricing &amp; {platformConfig.commissionPercent}% platform fee</li>
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Guardian-approved secure checkout for minors</li>
                  <li className="flex items-center gap-2"><CheckCircle2 className="w-4 h-4" /> Clear cancellation &amp; refund protection</li>
                </ul>
              </div>
            </div>
          </div>
        </section>
      </div>
    );
  };

  // --- PAGE 2: LOGIN PAGE ---
  const renderLoginPage = () => {
    const handleLogin = async (e) => {
      e.preventDefault();
      setLoginError('');
      const cleanInput = loginEmail.trim().toLowerCase();

      // Check Admin credentials directly (works even before seeding)
      if ((cleanInput === 'admin@skillswap.edu' || cleanInput === 'admin') && loginPassword === 'admin123') {
        await loginAsAdminNow();
        return;
      }

      const user = profiles.find(
        (p) =>
          (p.email || '').toLowerCase() === cleanInput ||
          (p.username || '').toLowerCase() === cleanInput
      );

      if (!user) {
        setLoginError('No account found with this email or username. Please register a real account or load sample students.');
        return;
      }
      if (user.passwordHash !== simpleHash(loginPassword)) {
        setLoginError('Incorrect password. Please try again.');
        return;
      }
      if (user.status === 'banned' || user.status === 'suspended') {
        setLoginError(`Your account is currently ${user.status}. Please contact platform support.`);
        return;
      }
      setCurrentUserId(user.id);
      navigate(user.role === 'admin' ? 'admin' : 'dashboard');
      showToast(`Welcome back, ${user.fullName}!`);
    };

    const handlePasswordReset = async (e) => {
      e.preventDefault();
      const user = profiles.find((p) => (p.email || '').toLowerCase() === resetEmail.trim().toLowerCase());
      if (!user) {
        setLoginError('No account found with that email.');
        return;
      }
      if (resetNewPassword.length < 8) {
        setLoginError('New password must be at least 8 characters.');
        return;
      }
      try {
        await updateDoc(pubDoc('profiles', user.id), { passwordHash: simpleHash(resetNewPassword) });
        showToast('Password has been reset! You can now log in.');
        setForgotMode(false);
        setLoginEmail(resetEmail);
        setLoginPassword('');
        setLoginError('');
      } catch (err) {
        console.error(err);
        setLoginError('Could not reset password.');
      }
    };

    const sampleStudents = profiles.filter((p) => p.role === 'student').slice(0, 3);

    return (
      <div className="min-h-screen flex items-center justify-center p-4 bg-slate-50 dark:bg-slate-950">
        <div className="w-full max-w-md bg-white dark:bg-slate-900 rounded-3xl shadow-xl border border-slate-200 dark:border-slate-800 p-8">
          <div className="text-center mb-6">
            <div
              onClick={() => navigate('landing')}
              className="w-12 h-12 rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white flex items-center justify-center mx-auto mb-3 shadow-lg cursor-pointer"
            >
              <Sparkles className="w-6 h-6" />
            </div>
            <h2 className="text-2xl font-extrabold text-slate-900 dark:text-white">
              {forgotMode ? 'Reset Your Password' : 'Welcome Back to Skill Swap'}
            </h2>
            <p className="text-sm text-slate-500 mt-1">
              {forgotMode ? 'Enter your registered email to set a new password.' : 'Sign in with your Email or Username.'}
            </p>
          </div>

          {loginError && (
            <div className="mb-4 p-3 rounded-xl bg-rose-50 dark:bg-rose-950/50 border border-rose-200 dark:border-rose-800 text-rose-700 dark:text-rose-300 text-sm flex items-start gap-2">
              <AlertTriangle className="w-4 h-4 shrink-0 mt-0.5" />
              <span>{loginError}</span>
            </div>
          )}

          {!forgotMode ? (
            <form onSubmit={handleLogin} className="space-y-4">
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Email or Username</label>
                <input
                  type="text"
                  required
                  value={loginEmail}
                  onChange={(e) => setLoginEmail(e.target.value)}
                  placeholder="you@gmail.com or username"
                  className="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white focus:ring-2 focus:ring-indigo-500 outline-none"
                />
              </div>
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Password</label>
                <input
                  type="password"
                  required
                  value={loginPassword}
                  onChange={(e) => setLoginPassword(e.target.value)}
                  placeholder="••••••••"
                  className="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white focus:ring-2 focus:ring-indigo-500 outline-none"
                />
              </div>
              <div className="flex justify-end">
                <button
                  type="button"
                  onClick={() => {
                    setForgotMode(true);
                    setLoginError('');
                  }}
                  className="text-xs font-semibold text-indigo-600 hover:underline"
                >
                  Forgot password?
                </button>
              </div>
              <button
                type="submit"
                className="w-full py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold shadow-md transition"
              >
                Log In
              </button>
            </form>
          ) : (
            <form onSubmit={handlePasswordReset} className="space-y-4">
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Registered Email</label>
                <input
                  type="email"
                  required
                  value={resetEmail}
                  onChange={(e) => setResetEmail(e.target.value)}
                  className="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white outline-none"
                />
              </div>
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">New Password</label>
                <input
                  type="password"
                  required
                  value={resetNewPassword}
                  onChange={(e) => setResetNewPassword(e.target.value)}
                  placeholder="Min 8 characters"
                  className="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white outline-none"
                />
              </div>
              <div className="flex gap-2">
                <button
                  type="button"
                  onClick={() => {
                    setForgotMode(false);
                    setLoginError('');
                  }}
                  className="w-1/3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 font-semibold text-sm"
                >
                  Back
                </button>
                <button
                  type="submit"
                  className="w-2/3 py-2.5 rounded-xl bg-indigo-600 text-white font-bold text-sm"
                >
                  Reset Password
                </button>
              </div>
            </form>
          )}

          {/* Direct Admin Access & Quick Sample Accounts */}
          <div className="mt-6 pt-5 border-t border-slate-200 dark:border-slate-800 space-y-3">
            <button
              type="button"
              onClick={loginAsAdminNow}
              className="w-full py-2.5 px-4 rounded-xl bg-slate-900 dark:bg-slate-800 hover:bg-slate-800 dark:hover:bg-slate-700 text-white text-xs font-bold flex items-center justify-center gap-2 shadow transition"
            >
              <Shield className="w-4 h-4 text-amber-400" />
              Instant Admin Dashboard Login (admin@skillswap.edu / admin123)
            </button>

            {sampleStudents.length === 0 ? (
              <button
                type="button"
                onClick={seedStarterCommunity}
                className="w-full py-2 px-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 text-emerald-700 dark:text-emerald-300 text-xs font-bold flex items-center justify-center gap-1.5"
              >
                <Zap className="w-3.5 h-3.5" /> Seed Sample Students (Aarav, Meera, Kabir)
              </button>
            ) : (
              <div>
                <p className="text-[11px] font-bold uppercase text-slate-400 mb-1.5">Quick Student Sign-In:</p>
                <div className="flex flex-wrap gap-1.5">
                  {sampleStudents.map((st) => (
                    <button
                      key={st.id}
                      type="button"
                      onClick={() => {
                        setCurrentUserId(st.id);
                        navigate('dashboard');
                        showToast(`Signed in as ${st.fullName}!`);
                      }}
                      className="px-2.5 py-1.5 rounded-lg bg-indigo-50 dark:bg-indigo-950/50 text-indigo-700 dark:text-indigo-300 text-xs font-semibold hover:bg-indigo-100 transition"
                    >
                      {st.fullName.split(' ')[0]} ({st.skillsKnown?.[0]?.name || 'Student'})
                    </button>
                  ))}
                </div>
              </div>
            )}
          </div>

          <p className="mt-6 text-center text-sm text-slate-500">
            Don&apos;t have an account?{' '}
            <button onClick={() => navigate('register')} className="text-indigo-600 font-bold hover:underline">
              Create Student Account
            </button>
          </p>
        </div>
      </div>
    );
  };

  // --- PAGE 3: REGISTRATION PAGE (WITH STRICT REAL DATA & SCHOOL VALIDATION) ---
  const renderRegisterPage = () => {
    const numericAge = Number(regForm.age);
    const isMinor = !isNaN(numericAge) && numericAge >= 8 && numericAge < 18;

    // Live school validation check so student gets immediate feedback
    const liveSchoolCheck = regForm.school.trim().length > 0 ? validateSchoolName(regForm.school) : null;

    const handleRegisterSubmit = async (e) => {
      e.preventDefault();
      const errors = {};

      // 1. Validate Full Name
      const nameCheck = validateFullName(regForm.fullName);
      if (!nameCheck.valid) errors.fullName = nameCheck.error;

      // 2. Validate Username
      const userCheck = validateUsername(regForm.username, profiles);
      if (!userCheck.valid) errors.username = userCheck.error;

      // 3. Validate Email
      const emailCheck = validateEmailAddress(regForm.email, profiles);
      if (!emailCheck.valid) errors.email = emailCheck.error;

      // 4. Validate Strong Password
      const pwd = regForm.password || '';
      if (pwd.length < 8 || !/[A-Z]/.test(pwd) || !/[a-z]/.test(pwd) || !/[0-9!@#$%^&*]/.test(pwd)) {
        errors.password = 'Password must be 8+ chars with uppercase, lowercase, and a number/symbol.';
      } else if (isGibberishOrFakeText(pwd)) {
        errors.password = 'Avoid predictable words like "password" or "qwerty".';
      }

      // 5. Validate Student Age (8 to 30)
      if (isNaN(numericAge) || numericAge < 8 || numericAge > 30) {
        errors.age = 'Enter a valid student age between 8 and 30 years.';
      }

      // 6. Validate City
      const cityCheck = validateCityName(regForm.city);
      if (!cityCheck.valid) errors.city = cityCheck.error;

      // 7. Validate Real School / Institution Name
      const schoolCheck = validateSchoolName(regForm.school);
      if (!schoolCheck.valid) errors.school = schoolCheck.error;

      // 8. Validate Parent/Guardian Details if Under 18
      if (isMinor && platformConfig.requireGuardianUnder18) {
        const gNameCheck = validateFullName(regForm.guardianName);
        if (!gNameCheck.valid) {
          errors.guardianName = 'Enter Parent/Guardian real Full Name (First & Last name).';
        }
        const gContact = (regForm.guardianContact || '').trim();
        const validPhone = /^[6-9]\d{9}$/.test(gContact.replace(/[\s-]/g, ''));
        const validGuardianEmail = /^[a-z0-9._%+-]{3,}@[a-z0-9.-]{2,}\.[a-z]{2,}$/i.test(gContact);
        if (!validPhone && !validGuardianEmail) {
          errors.guardianContact = 'Enter a valid 10-digit Indian mobile number or Guardian email address.';
        }
        if (!regForm.guardianConsentChecked) {
          errors.guardianConsentChecked = 'Parent/Guardian consent is mandatory for learners under 18.';
        }
      }

      setRegErrors(errors);
      if (Object.keys(errors).length > 0) {
        showToast('Please fix the highlighted invalid fields before creating your account.', 'error');
        return;
      }

      const newId = `student_${Date.now()}`;
      const cleanName = regForm.fullName.trim();
      const initials = cleanName
        .split(/\s+/)
        .map((n) => n[0])
        .join('')
        .slice(0, 2)
        .toUpperCase();

      const newProfile = {
        id: newId,
        fullName: cleanName,
        username: regForm.username.trim().toLowerCase(),
        email: regForm.email.trim().toLowerCase(),
        passwordHash: simpleHash(regForm.password),
        age: numericAge,
        isMinor,
        guardianName: isMinor ? regForm.guardianName.trim() : '',
        guardianContact: isMinor ? regForm.guardianContact.trim() : '',
        guardianApproved: !isMinor, // Under-18 users must verify guardian consent in Settings
        emailVerified: true,
        city: regForm.city.trim(),
        school: regForm.school.trim(),
        showSchoolPublicly: regForm.showSchoolPublicly,
        bio: regForm.bio.trim() || `Student at ${regForm.school.trim()} excited to exchange skills!`,
        avatarColor: AVATAR_COLORS[profiles.length % AVATAR_COLORS.length],
        avatarInitials: initials,
        role: 'student',
        status: 'active',
        blockedUsers: [],
        skillsKnown: [],
        skillsWanted: [],
        availability: {
          days: ['Sat', 'Sun'],
          timeSlot: '5:00 PM - 7:00 PM',
          duration: '45 mins',
          mode: 'Online'
        },
        createdAt: new Date().toISOString()
      };

      setProfiles((prev) => [...prev, newProfile]);
      if (firebaseUser) {
        try {
          await setDoc(pubDoc('profiles', newId), newProfile);
        } catch (err) {
          console.error('Registration Firestore save error:', err);
        }
      }

      setCurrentUserId(newId);
      setRegErrors({});
      navigate('edit-profile');
      showToast('Account verified & created! Add your skills now to find matches.');
    };

    return (
      <div className="min-h-screen py-10 px-4 bg-slate-50 dark:bg-slate-950 flex items-center justify-center">
        <div className="w-full max-w-2xl bg-white dark:bg-slate-900 rounded-3xl shadow-xl border border-slate-200 dark:border-slate-800 p-6 sm:p-10">
          <div className="flex items-center justify-between mb-6">
            <div>
              <h2 className="text-2xl sm:text-3xl font-black text-slate-900 dark:text-white">
                Create Verified Student Account
              </h2>
              <p className="text-sm text-slate-500 mt-1">
                Real identity &amp; genuine school/college details are required to keep students safe.
              </p>
            </div>
            <Badge variant={platformConfig.registrationFee > 0 ? 'amber' : 'emerald'}>
              {platformConfig.registrationFee > 0
                ? `Fee: ₹${platformConfig.registrationFee}`
                : 'Free Registration'}
            </Badge>
          </div>

          <form onSubmit={handleRegisterSubmit} className="space-y-4">
            <div className="grid sm:grid-cols-2 gap-4">
              {/* Full Name */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">
                  Real Full Name (First &amp; Last) *
                </label>
                <input
                  type="text"
                  value={regForm.fullName}
                  onChange={(e) => setRegForm({ ...regForm, fullName: e.target.value })}
                  placeholder="e.g., Rohan Verma"
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.fullName ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                {regErrors.fullName && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.fullName}</p>
                )}
              </div>

              {/* Username */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Username *</label>
                <input
                  type="text"
                  value={regForm.username}
                  onChange={(e) => setRegForm({ ...regForm, username: e.target.value })}
                  placeholder="e.g., rohan_codes"
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.username ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                {regErrors.username && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.username}</p>
                )}
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              {/* Email */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Email Address *</label>
                <input
                  type="email"
                  value={regForm.email}
                  onChange={(e) => setRegForm({ ...regForm, email: e.target.value })}
                  placeholder="e.g., rohan.verma@gmail.com"
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.email ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                {regErrors.email && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.email}</p>
                )}
              </div>

              {/* Password */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Strong Password *</label>
                <input
                  type="password"
                  value={regForm.password}
                  onChange={(e) => setRegForm({ ...regForm, password: e.target.value })}
                  placeholder="8+ chars, Uppercase & Number"
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.password ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                {regErrors.password && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.password}</p>
                )}
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              {/* Age */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Student Age (8–30) *</label>
                <input
                  type="number"
                  min="8"
                  max="30"
                  value={regForm.age}
                  onChange={(e) => setRegForm({ ...regForm, age: e.target.value })}
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.age ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                {regErrors.age && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.age}</p>
                )}
              </div>

              {/* City */}
              <div>
                <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Real City *</label>
                <input
                  type="text"
                  list="cities-list"
                  value={regForm.city}
                  onChange={(e) => setRegForm({ ...regForm, city: e.target.value })}
                  placeholder="e.g., Delhi, Mumbai, Bengaluru"
                  className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                    regErrors.city ? 'border-rose-500' : 'border-slate-200 dark:border-slate-700'
                  } text-slate-900 dark:text-white outline-none`}
                />
                <datalist id="cities-list">
                  {MAJOR_CITIES.map((c) => (
                    <option key={c} value={c} />
                  ))}
                </datalist>
                {regErrors.city && (
                  <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.city}</p>
                )}
              </div>
            </div>

            {/* Real School / College Name with Live Authenticity Checker */}
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">
                Real School / College / University Name *
              </label>
              <input
                type="text"
                list="schools-list"
                value={regForm.school}
                onChange={(e) => setRegForm({ ...regForm, school: e.target.value })}
                placeholder="Enter official name (e.g., Delhi Public School, Kendriya Vidyalaya, St. Xavier's College)"
                className={`w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border ${
                  regErrors.school || (liveSchoolCheck && !liveSchoolCheck.valid)
                    ? 'border-rose-500'
                    : liveSchoolCheck?.valid
                    ? 'border-emerald-500'
                    : 'border-slate-200 dark:border-slate-700'
                } text-slate-900 dark:text-white outline-none`}
              />
              <datalist id="schools-list">
                {KNOWN_REAL_INSTITUTIONS.map((inst) => (
                  <option key={inst} value={inst} />
                ))}
              </datalist>

              {/* Live Feedback Badge for School Name */}
              {regErrors.school ? (
                <p className="text-xs text-rose-600 font-bold mt-1.5 flex items-start gap-1">
                  <XCircle className="w-4 h-4 shrink-0 mt-0.5" /> {regErrors.school}
                </p>
              ) : liveSchoolCheck ? (
                liveSchoolCheck.valid ? (
                  <p className="text-xs text-emerald-600 font-semibold mt-1.5 flex items-center gap-1">
                    <CheckCircle2 className="w-4 h-4" /> Valid Educational Institution recognized.
                  </p>
                ) : (
                  <p className="text-xs text-rose-600 font-semibold mt-1.5 flex items-start gap-1">
                    <AlertTriangle className="w-4 h-4 shrink-0 mt-0.5" /> {liveSchoolCheck.error}
                  </p>
                )
              ) : (
                <p className="text-[11px] text-slate-400 mt-1">
                  Fake or random school names (e.g., &ldquo;abc school&rdquo;, &ldquo;asdf&rdquo;, &ldquo;test&rdquo;) are automatically rejected.
                </p>
              )}

              <label className="mt-2 inline-flex items-center gap-2 text-xs text-slate-600 dark:text-slate-400 cursor-pointer">
                <input
                  type="checkbox"
                  checked={regForm.showSchoolPublicly}
                  onChange={(e) => setRegForm({ ...regForm, showSchoolPublicly: e.target.checked })}
                  className="rounded text-indigo-600"
                />
                Show my school name publicly on my student profile card
              </label>
            </div>

            {/* Parent / Guardian Consent Section for Under-18 Users */}
            {isMinor && platformConfig.requireGuardianUnder18 && (
              <div className="p-4 rounded-2xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 space-y-3">
                <div className="flex items-center gap-2 text-amber-800 dark:text-amber-300 font-bold text-sm">
                  <ShieldCheck className="w-5 h-5" />
                  Parent / Guardian Consent Required (Under 18)
                </div>
                <div className="grid sm:grid-cols-2 gap-3">
                  <div>
                    <input
                      type="text"
                      value={regForm.guardianName}
                      onChange={(e) => setRegForm({ ...regForm, guardianName: e.target.value })}
                      placeholder="Parent/Guardian Full Name *"
                      className="w-full px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-amber-300 dark:border-amber-700 text-sm outline-none"
                    />
                    {regErrors.guardianName && (
                      <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.guardianName}</p>
                    )}
                  </div>
                  <div>
                    <input
                      type="text"
                      value={regForm.guardianContact}
                      onChange={(e) => setRegForm({ ...regForm, guardianContact: e.target.value })}
                      placeholder="Guardian 10-digit Mobile or Email *"
                      className="w-full px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-amber-300 dark:border-amber-700 text-sm outline-none"
                    />
                    {regErrors.guardianContact && (
                      <p className="text-xs text-rose-600 font-semibold mt-1">{regErrors.guardianContact}</p>
                    )}
                  </div>
                </div>
                <label className="flex items-start gap-2 text-xs text-amber-900 dark:text-amber-200 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={regForm.guardianConsentChecked}
                    onChange={(e) => setRegForm({ ...regForm, guardianConsentChecked: e.target.checked })}
                    className="mt-0.5 rounded text-indigo-600"
                  />
                  <span>
                    I confirm my Parent/Guardian has consented to my registration and supervised online skill learning on Skill Swap.
                  </span>
                </label>
                {regErrors.guardianConsentChecked && (
                  <p className="text-xs text-rose-600 font-semibold">{regErrors.guardianConsentChecked}</p>
                )}
              </div>
            )}

            <button
              type="submit"
              className="w-full py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-bold shadow-lg transition"
            >
              Verify &amp; Create Student Account
            </button>
          </form>

          <p className="mt-5 text-center text-sm text-slate-500">
            Already registered?{' '}
            <button onClick={() => navigate('login')} className="text-indigo-600 font-bold hover:underline">
              Log In Here
            </button>
          </p>
        </div>
      </div>
    );
  };

  // --- PAGE 4: STUDENT DASHBOARD ---
  const renderDashboardPage = () => {
    const completion = calculateProfileCompletion(currentUser);
    const mySessions = sessions.filter(
      (s) => s.studentId === currentUser.id || s.teacherId === currentUser.id
    );
    const upcomingSessions = mySessions.filter((s) => s.status === 'accepted' || s.status === 'pending');
    const completedSessions = mySessions.filter((s) => s.status === 'completed');
    const pendingConns = connections.filter(
      (c) => c.toId === currentUser.id && c.status === 'pending'
    );

    const activityData = [
      { name: 'Skills Offered', count: currentUser.skillsKnown?.length || 0 },
      { name: 'Want to Learn', count: currentUser.skillsWanted?.length || 0 },
      { name: 'Smart Matches', count: mutualMatches.length + oneWayMatches.length },
      { name: 'Sessions', count: mySessions.length }
    ];

    return (
      <div className="space-y-6">
        {/* Welcome & Profile Completion */}
        <div className="p-6 sm:p-8 rounded-3xl bg-gradient-to-r from-indigo-600 via-violet-600 to-purple-700 text-white shadow-xl flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div>
            <div className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/15 text-xs font-bold mb-2">
              <GraduationCap className="w-3.5 h-3.5" /> {currentUser.school}
            </div>
            <h1 className="text-2xl sm:text-3xl font-black">Welcome back, {currentUser.fullName}!</h1>
            <p className="text-indigo-100 text-sm mt-1">
              You have {mutualMatches.length} Perfect Skill Exchange {mutualMatches.length === 1 ? 'Match' : 'Matches'} waiting.
            </p>
          </div>

          <div className="bg-white/10 backdrop-blur-md p-4 rounded-2xl border border-white/20 min-w-[240px]">
            <div className="flex justify-between text-xs font-bold mb-1.5">
              <span>Profile Completion</span>
              <span>{completion}%</span>
            </div>
            <div className="w-full h-2.5 bg-white/20 rounded-full overflow-hidden">
              <div className="h-full bg-emerald-400 rounded-full transition-all" style={{ width: `${completion}%` }} />
            </div>
            <button
              onClick={() => navigate('edit-profile')}
              className="mt-2.5 text-xs font-bold underline hover:text-emerald-300"
            >
              {completion < 100 ? 'Complete profile & add skills →' : 'Edit skills & availability →'}
            </button>
          </div>
        </div>

        {/* Under-18 Guardian Notice */}
        {currentUser.isMinor && !currentUser.guardianApproved && (
          <div className="p-4 rounded-2xl bg-amber-50 dark:bg-amber-950/40 border border-amber-300 dark:border-amber-800 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div className="flex items-center gap-3 text-amber-900 dark:text-amber-200 text-sm">
              <Shield className="w-5 h-5 text-amber-600 shrink-0" />
              <span>
                <strong>Guardian Approval Pending:</strong> Complete parent/guardian verification in Settings to unlock direct connections &amp; paid sessions.
              </span>
            </div>
            <button
              onClick={() => navigate('settings')}
              className="px-4 py-2 rounded-xl bg-amber-600 text-white text-xs font-bold shrink-0"
            >
              Verify Guardian Consent
            </button>
          </div>
        )}

        {/* Stats Grid */}
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <div onClick={() => navigate('matching')} className="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer hover:border-indigo-400 transition">
            <div className="text-xs font-bold uppercase text-slate-400">Mutual Swaps</div>
            <div className="text-3xl font-black text-emerald-600 mt-1">{mutualMatches.length}</div>
            <div className="text-xs text-slate-500 mt-1">Perfect 2-way matches</div>
          </div>
          <div onClick={() => navigate('messages')} className="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer hover:border-indigo-400 transition">
            <div className="text-xs font-bold uppercase text-slate-400">Pending Requests</div>
            <div className="text-3xl font-black text-amber-500 mt-1">{pendingConns.length}</div>
            <div className="text-xs text-slate-500 mt-1">Awaiting your reply</div>
          </div>
          <div onClick={() => navigate('sessions')} className="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer hover:border-indigo-400 transition">
            <div className="text-xs font-bold uppercase text-slate-400">Upcoming Sessions</div>
            <div className="text-3xl font-black text-indigo-600 mt-1">{upcomingSessions.length}</div>
            <div className="text-xs text-slate-500 mt-1">Scheduled &amp; requested</div>
          </div>
          <div onClick={() => navigate('sessions')} className="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer hover:border-indigo-400 transition">
            <div className="text-xs font-bold uppercase text-slate-400">Completed</div>
            <div className="text-3xl font-black text-violet-600 mt-1">{completedSessions.length}</div>
            <div className="text-xs text-slate-500 mt-1">Sessions finished</div>
          </div>
        </div>

        {/* Main 2-Column Content */}
        <div className="grid lg:grid-cols-3 gap-6">
          {/* Suggested Smart Matches */}
          <div className="lg:col-span-2 p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div className="flex items-center justify-between mb-4">
              <h3 className="text-lg font-extrabold flex items-center gap-2">
                <Zap className="w-5 h-5 text-amber-500" /> Suggested Skill Matches
              </h3>
              <button onClick={() => navigate('matching')} className="text-xs font-bold text-indigo-600 hover:underline">
                View All Matches →
              </button>
            </div>

            {mutualMatches.length === 0 && oneWayMatches.length === 0 ? (
              <div className="text-center py-8 text-slate-500 text-sm">
                Add skills you know and skills you want to learn in{' '}
                <button onClick={() => navigate('edit-profile')} className="text-indigo-600 font-bold underline">
                  Edit Profile
                </button>{' '}
                to unlock instant matches!
              </div>
            ) : (
              <div className="space-y-3">
                {[...mutualMatches.slice(0, 2), ...oneWayMatches.slice(0, 1)].map((m) => (
                  <div
                    key={m.student.id}
                    className="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700 flex flex-col sm:flex-row sm:items-center justify-between gap-4"
                  >
                    <div className="flex items-center gap-3">
                      <Avatar profile={m.student} />
                      <div>
                        <div className="flex items-center gap-2 flex-wrap">
                          <span className="font-bold">{m.student.fullName}</span>
                          {m.iTeachThem ? (
                            <Badge variant="emerald">Perfect Skill Match!</Badge>
                          ) : (
                            <Badge variant="indigo">Mentor Match</Badge>
                          )}
                        </div>
                        <p className="text-xs text-slate-500 mt-0.5">
                          Teaches: <strong>{m.theyTeachMe.map((s) => s.name).join(', ')}</strong>
                          {m.iTeachThem && (
                            <> • Wants: <strong>{m.iTeachThem.map((s) => s.name).join(', ')}</strong></>
                          )}
                        </p>
                      </div>
                    </div>
                    <div className="flex gap-2">
                      <button
                        onClick={() => navigate('student-detail', m.student.id)}
                        className="px-3 py-1.5 rounded-xl border border-slate-300 dark:border-slate-600 text-xs font-bold"
                      >
                        Profile
                      </button>
                      <button
                        onClick={() => handleSendConnection(m.student, m.iTeachThem ? 'swap' : 'paid')}
                        className="px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700"
                      >
                        Connect
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>

          {/* Learning Activity Chart */}
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
            <h3 className="text-lg font-extrabold mb-4">Learning Activity</h3>
            <div className="h-56">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart data={activityData}>
                  <CartesianGrid strokeDasharray="3 3" opacity={0.15} />
                  <XAxis dataKey="name" tick={{ fontSize: 11 }} />
                  <YAxis allowDecimals={false} tick={{ fontSize: 11 }} />
                  <Tooltip />
                  <Bar dataKey="count" fill="#6366f1" radius={[8, 8, 0, 0]} />
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        </div>
      </div>
    );
  };

  // --- PAGE 5 & 9: MY PROFILE & STUDENT PROFILE DETAILS ---
  const renderProfileView = (targetProfile, isOwn = false) => {
    if (!targetProfile) {
      return (
        <div className="text-center py-16">
          <p className="text-slate-500">Student profile not found.</p>
          <button onClick={() => navigate('explore')} className="mt-4 px-4 py-2 rounded-xl bg-indigo-600 text-white text-sm font-bold">
            Back to Explore
          </button>
        </div>
      );
    }

    const userReviews = reviews.filter((r) => r.targetUserId === targetProfile.id && !r.hidden);
    const avgRating =
      userReviews.length > 0
        ? (userReviews.reduce((acc, r) => acc + Number(r.rating), 0) / userReviews.length).toFixed(1)
        : 'New';

    return (
      <div className="max-w-4xl mx-auto space-y-6">
        <div className="p-6 sm:p-8 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-6">
            <div className="flex items-center gap-4">
              <Avatar profile={targetProfile} size="xl" />
              <div>
                <div className="flex items-center gap-2 flex-wrap">
                  <h2 className="text-2xl font-black">{targetProfile.fullName}</h2>
                  <Badge variant="emerald">
                    <ShieldCheck className="w-3.5 h-3.5" /> Verified Student
                  </Badge>
                  <Badge variant="amber">
                    <Star className="w-3.5 h-3.5 fill-amber-500 text-amber-500" /> {avgRating} ({userReviews.length})
                  </Badge>
                </div>
                <p className="text-sm text-slate-500 mt-1 flex flex-wrap items-center gap-3">
                  <span className="flex items-center gap-1">
                    <MapPin className="w-4 h-4" /> {targetProfile.city} • Age {targetProfile.age}
                  </span>
                  {(isOwn || targetProfile.showSchoolPublicly) && (
                    <span className="flex items-center gap-1 text-indigo-600 dark:text-indigo-400 font-semibold">
                      <GraduationCap className="w-4 h-4" /> {targetProfile.school}
                    </span>
                  )}
                </p>
              </div>
            </div>

            <div className="flex flex-wrap gap-2">
              {isOwn ? (
                <button
                  onClick={() => navigate('edit-profile')}
                  className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold flex items-center gap-2 hover:bg-indigo-700"
                >
                  <Edit3 className="w-4 h-4" /> Edit Profile &amp; Skills
                </button>
              ) : (
                <>
                  <button
                    onClick={() => handleSendConnection(targetProfile, 'swap')}
                    className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold hover:bg-indigo-700"
                  >
                    Connect
                  </button>
                  <button
                    onClick={() => setSessionModalTarget(targetProfile)}
                    className="px-4 py-2.5 rounded-xl bg-emerald-600 text-white text-sm font-bold hover:bg-emerald-700"
                  >
                    Book Session
                  </button>
                  <button
                    onClick={() => setReportModalTarget(targetProfile)}
                    className="p-2.5 rounded-xl border border-slate-300 dark:border-slate-700 text-slate-500 hover:text-rose-600"
                    title="Report Student"
                  >
                    <Flag className="w-4 h-4" />
                  </button>
                  <button
                    onClick={() => handleBlockUser(targetProfile.id)}
                    className="p-2.5 rounded-xl border border-slate-300 dark:border-slate-700 text-slate-500 hover:text-rose-600"
                    title="Block Student"
                  >
                    <Ban className="w-4 h-4" />
                  </button>
                </>
              )}
            </div>
          </div>

          <p className="mt-5 text-slate-600 dark:text-slate-300 text-sm leading-relaxed">
            {targetProfile.bio}
          </p>

          <div className="mt-5 pt-5 border-t border-slate-200 dark:border-slate-800 flex flex-wrap gap-4 text-xs font-semibold text-slate-500">
            <span>Days: {(targetProfile.availability?.days || []).join(', ') || 'Flexible'}</span>
            <span>• Time: {targetProfile.availability?.timeSlot || 'Evenings'}</span>
            <span>• Duration: {targetProfile.availability?.duration || '45 mins'}</span>
            <span>• Mode: {targetProfile.availability?.mode || 'Online'}</span>
          </div>
        </div>

        {/* Skills Offered */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <h3 className="text-lg font-extrabold mb-4">Skills I Can Teach ({targetProfile.skillsKnown?.length || 0})</h3>
          {(targetProfile.skillsKnown || []).length === 0 ? (
            <p className="text-sm text-slate-500">No teaching skills listed yet.</p>
          ) : (
            <div className="grid sm:grid-cols-2 gap-4">
              {targetProfile.skillsKnown.map((sk) => (
                <div key={sk.id} className="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700">
                  <div className="flex items-center justify-between gap-2">
                    <span className="font-bold text-base">{sk.name}</span>
                    <Badge variant="violet">{sk.level}</Badge>
                  </div>
                  <div className="text-xs text-slate-400 mt-0.5">{sk.category}</div>
                  <p className="text-xs text-slate-600 dark:text-slate-300 mt-2">{sk.description}</p>
                  {sk.qualification && (
                    <p className="text-[11px] font-semibold text-indigo-600 dark:text-indigo-400 mt-1.5">
                      Credential: {sk.qualification}
                    </p>
                  )}
                  <div className="mt-3 flex flex-wrap gap-1.5">
                    {sk.offersSwap !== false && <Badge variant="emerald">Free Skill Swap</Badge>}
                    {sk.offersPaid && Number(sk.paidRate) > 0 && (
                      <Badge variant="amber">Paid: ₹{sk.paidRate}/session</Badge>
                    )}
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>

        {/* Skills Wanted */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <h3 className="text-lg font-extrabold mb-3">Skills I Want to Learn</h3>
          <div className="flex flex-wrap gap-2">
            {(targetProfile.skillsWanted || []).length === 0 ? (
              <span className="text-sm text-slate-500">No learning goals added yet.</span>
            ) : (
              targetProfile.skillsWanted.map((sw) => (
                <Badge key={sw.id} variant="indigo">
                  {sw.name} ({sw.targetLevel})
                </Badge>
              ))
            )}
          </div>
        </div>

        {/* Student Reviews */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <h3 className="text-lg font-extrabold mb-3">Peer Reviews ({userReviews.length})</h3>
          {userReviews.length === 0 ? (
            <p className="text-sm text-slate-500">No reviews yet.</p>
          ) : (
            <div className="space-y-3">
              {userReviews.map((rev) => (
                <div key={rev.id} className="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/50 border border-slate-200 dark:border-slate-700">
                  <div className="flex items-center justify-between">
                    <span className="font-bold text-sm">{rev.reviewerName}</span>
                    <span className="text-xs font-bold text-amber-500 flex items-center gap-1">
                      <Star className="w-3.5 h-3.5 fill-amber-500" /> {rev.rating}/5
                    </span>
                  </div>
                  <p className="text-xs text-slate-600 dark:text-slate-300 mt-1">{rev.comment}</p>
                </div>
              ))}
            </div>
          )}
        </div>
      </div>
    );
  };

  // --- PAGE 6: EDIT PROFILE & SKILLS ---
  const EditProfileSection = () => {
    const [fullName, setFullName] = useState(currentUser.fullName || '');
    const [city, setCity] = useState(currentUser.city || '');
    const [school, setSchool] = useState(currentUser.school || '');
    const [showSchoolPublicly, setShowSchoolPublicly] = useState(currentUser.showSchoolPublicly !== false);
    const [bio, setBio] = useState(currentUser.bio || '');
    const [days, setDays] = useState(currentUser.availability?.days || []);
    const [timeSlot, setTimeSlot] = useState(currentUser.availability?.timeSlot || '5:00 PM - 7:00 PM');
    const [duration, setDuration] = useState(currentUser.availability?.duration || '45 mins');
    const [mode, setMode] = useState(currentUser.availability?.mode || 'Online');
    const [skillsKnown, setSkillsKnown] = useState(currentUser.skillsKnown || []);
    const [skillsWanted, setSkillsWanted] = useState(currentUser.skillsWanted || []);

    const [newSkill, setNewSkill] = useState({
      name: '',
      category: platformConfig.categories[0] || 'Academics & STEM',
      level: 'Intermediate',
      description: '',
      qualification: '',
      offersSwap: true,
      offersPaid: false,
      paidRate: 200
    });
    const [wantedInput, setWantedInput] = useState({
      name: '',
      category: platformConfig.categories[0] || 'Music & Audio',
      targetLevel: 'Beginner'
    });

    const handleAddKnownSkill = () => {
      if (!newSkill.name.trim() || isGibberishOrFakeText(newSkill.name)) {
        showToast('Enter a real skill name (e.g., Guitar, Python, Mathematics).', 'error');
        return;
      }
      setSkillsKnown([...skillsKnown, { ...newSkill, id: `sk_${Date.now()}`, name: newSkill.name.trim() }]);
      setNewSkill({ ...newSkill, name: '', description: '', qualification: '' });
    };

    const handleAddWantedSkill = () => {
      if (!wantedInput.name.trim() || isGibberishOrFakeText(wantedInput.name)) {
        showToast('Enter a real skill you want to learn.', 'error');
        return;
      }
      setSkillsWanted([...skillsWanted, { ...wantedInput, id: `sw_${Date.now()}`, name: wantedInput.name.trim() }]);
      setWantedInput({ ...wantedInput, name: '' });
    };

    const handleSaveProfile = async (e) => {
      e.preventDefault();
      const nameCheck = validateFullName(fullName);
      if (!nameCheck.valid) {
        showToast(nameCheck.error, 'error');
        return;
      }
      const cityCheck = validateCityName(city);
      if (!cityCheck.valid) {
        showToast(cityCheck.error, 'error');
        return;
      }
      const schoolCheck = validateSchoolName(school);
      if (!schoolCheck.valid) {
        showToast(schoolCheck.error, 'error');
        return;
      }

      const updated = {
        ...currentUser,
        fullName: fullName.trim(),
        city: city.trim(),
        school: school.trim(),
        showSchoolPublicly,
        bio: bio.trim(),
        skillsKnown,
        skillsWanted,
        availability: { days, timeSlot, duration, mode }
      };

      setProfiles((prev) => prev.map((p) => (p.id === currentUser.id ? updated : p)));
      if (firebaseUser) {
        try {
          await updateDoc(pubDoc('profiles', currentUser.id), {
            fullName: updated.fullName,
            city: updated.city,
            school: updated.school,
            showSchoolPublicly: updated.showSchoolPublicly,
            bio: updated.bio,
            skillsKnown: updated.skillsKnown,
            skillsWanted: updated.skillsWanted,
            availability: updated.availability
          });
        } catch (err) {
          console.error(err);
        }
      }
      showToast('Profile & skills saved!');
      navigate('my-profile');
    };

    return (
      <form onSubmit={handleSaveProfile} className="max-w-4xl mx-auto space-y-6">
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4">
          <h2 className="text-xl font-black">Edit Personal &amp; School Information</h2>
          <div className="grid sm:grid-cols-3 gap-4">
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Full Name</label>
              <input
                value={fullName}
                onChange={(e) => setFullName(e.target.value)}
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">City</label>
              <input
                value={city}
                onChange={(e) => setCity(e.target.value)}
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Real School / College</label>
              <input
                list="edit-schools-list"
                value={school}
                onChange={(e) => setSchool(e.target.value)}
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
              <datalist id="edit-schools-list">
                {KNOWN_REAL_INSTITUTIONS.map((inst) => (
                  <option key={inst} value={inst} />
                ))}
              </datalist>
            </div>
          </div>
          <div>
            <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Short Introduction</label>
            <textarea
              rows={2}
              value={bio}
              onChange={(e) => setBio(e.target.value)}
              className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
          </div>
          <label className="inline-flex items-center gap-2 text-xs text-slate-500 cursor-pointer">
            <input
              type="checkbox"
              checked={showSchoolPublicly}
              onChange={(e) => setShowSchoolPublicly(e.target.checked)}
            />
            Display school name publicly on Explore cards
          </label>
        </div>

        {/* Skills I Know Builder */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4">
          <h3 className="text-lg font-extrabold">Skills I Know (Teaching)</h3>
          <div className="grid sm:grid-cols-3 gap-3">
            <input
              placeholder="Skill name (e.g. Guitar, Python)"
              value={newSkill.name}
              onChange={(e) => setNewSkill({ ...newSkill, name: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
            <select
              value={newSkill.category}
              onChange={(e) => setNewSkill({ ...newSkill, category: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              {platformConfig.categories.map((c) => (
                <option key={c} value={c}>{c}</option>
              ))}
            </select>
            <select
              value={newSkill.level}
              onChange={(e) => setNewSkill({ ...newSkill, level: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              {EXPERIENCE_LEVELS.map((l) => (
                <option key={l} value={l}>{l}</option>
              ))}
            </select>
          </div>
          <div className="grid sm:grid-cols-2 gap-3">
            <input
              placeholder="What you will teach (topics)"
              value={newSkill.description}
              onChange={(e) => setNewSkill({ ...newSkill, description: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
            <input
              placeholder="Experience / Qualification (optional)"
              value={newSkill.qualification}
              onChange={(e) => setNewSkill({ ...newSkill, qualification: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
          </div>
          <div className="flex flex-wrap items-center justify-between gap-3">
            <div className="flex flex-wrap items-center gap-4 text-xs font-semibold">
              <label className="flex items-center gap-1.5">
                <input
                  type="checkbox"
                  checked={newSkill.offersSwap}
                  onChange={(e) => setNewSkill({ ...newSkill, offersSwap: e.target.checked })}
                />
                Free Skill Exchange
              </label>
              <label className="flex items-center gap-1.5">
                <input
                  type="checkbox"
                  checked={newSkill.offersPaid}
                  onChange={(e) => setNewSkill({ ...newSkill, offersPaid: e.target.checked })}
                />
                Paid Session (₹)
              </label>
              {newSkill.offersPaid && (
                <input
                  type="number"
                  min="50"
                  max="2000"
                  value={newSkill.paidRate}
                  onChange={(e) => setNewSkill({ ...newSkill, paidRate: Number(e.target.value) })}
                  className="w-24 px-2.5 py-1 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
                />
              )}
            </div>
            <button
              type="button"
              onClick={handleAddKnownSkill}
              className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold flex items-center gap-1"
            >
              <Plus className="w-4 h-4" /> Add Skill
            </button>
          </div>

          <div className="flex flex-wrap gap-2 pt-2">
            {skillsKnown.map((sk) => (
              <div key={sk.id} className="px-3 py-1.5 rounded-xl bg-indigo-50 dark:bg-indigo-950/50 border border-indigo-200 dark:border-indigo-800 text-xs font-semibold flex items-center gap-2">
                <span>
                  {sk.name} ({sk.level}) {sk.offersPaid ? `• ₹${sk.paidRate}` : ''}
                </span>
                <button
                  type="button"
                  onClick={() => setSkillsKnown(skillsKnown.filter((s) => s.id !== sk.id))}
                  className="text-rose-500 hover:text-rose-700"
                >
                  <X className="w-3.5 h-3.5" />
                </button>
              </div>
            ))}
          </div>
        </div>

        {/* Skills I Want to Learn */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4">
          <h3 className="text-lg font-extrabold">Skills I Want to Learn</h3>
          <div className="flex flex-wrap gap-3">
            <input
              placeholder="Skill to learn (e.g. Mathematics)"
              value={wantedInput.name}
              onChange={(e) => setWantedInput({ ...wantedInput, name: e.target.value })}
              className="flex-1 min-w-[180px] px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
            <select
              value={wantedInput.targetLevel}
              onChange={(e) => setWantedInput({ ...wantedInput, targetLevel: e.target.value })}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              {EXPERIENCE_LEVELS.map((l) => (
                <option key={l} value={l}>{l}</option>
              ))}
            </select>
            <button
              type="button"
              onClick={handleAddWantedSkill}
              className="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1"
            >
              <Plus className="w-4 h-4" /> Add Goal
            </button>
          </div>
          <div className="flex flex-wrap gap-2">
            {skillsWanted.map((sw) => (
              <div key={sw.id} className="px-3 py-1.5 rounded-xl bg-emerald-50 dark:bg-emerald-950/50 border border-emerald-200 dark:border-emerald-800 text-xs font-semibold flex items-center gap-2">
                <span>{sw.name} ({sw.targetLevel})</span>
                <button
                  type="button"
                  onClick={() => setSkillsWanted(skillsWanted.filter((s) => s.id !== sw.id))}
                  className="text-rose-500"
                >
                  <X className="w-3.5 h-3.5" />
                </button>
              </div>
            ))}
          </div>
        </div>

        {/* Weekly Availability */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4">
          <h3 className="text-lg font-extrabold">Weekly Availability</h3>
          <div className="flex flex-wrap gap-2">
            {DAYS_OF_WEEK.map((d) => {
              const active = days.includes(d);
              return (
                <button
                  key={d}
                  type="button"
                  onClick={() => setDays(active ? days.filter((x) => x !== d) : [...days, d])}
                  className={`px-3.5 py-1.5 rounded-xl text-xs font-bold border transition ${
                    active
                      ? 'bg-indigo-600 text-white border-indigo-600'
                      : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'
                  }`}
                >
                  {d}
                </button>
              );
            })}
          </div>
          <div className="grid sm:grid-cols-3 gap-3">
            <input
              value={timeSlot}
              onChange={(e) => setTimeSlot(e.target.value)}
              placeholder="e.g. 5:00 PM - 7:00 PM"
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
            <select
              value={duration}
              onChange={(e) => setDuration(e.target.value)}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              <option value="30 mins">30 mins</option>
              <option value="45 mins">45 mins</option>
              <option value="60 mins">60 mins</option>
            </select>
            <select
              value={mode}
              onChange={(e) => setMode(e.target.value)}
              className="px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              <option value="Online">Online (Supervised Video)</option>
              <option value="Supervised School/Library">Supervised School/Library</option>
            </select>
          </div>
        </div>

        <button type="submit" className="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold shadow-lg">
          Save Profile Changes
        </button>
      </form>
    );
  };

  // --- PAGE 7: EXPLORE STUDENTS ---
  const ExploreSection = () => {
    const [searchSkill, setSearchSkill] = useState('');
    const [searchCity, setSearchCity] = useState('');
    const [filterCategory, setFilterCategory] = useState('All');
    const [filterLevel, setFilterLevel] = useState('All');
    const [filterMethod, setFilterMethod] = useState('All');

    const filteredStudents = profiles.filter((p) => {
      if (p.id === currentUser.id || p.role !== 'student' || p.status !== 'active') return false;
      if ((currentUser.blockedUsers || []).includes(p.id)) return false;

      if (searchCity.trim() && !(p.city || '').toLowerCase().includes(searchCity.trim().toLowerCase())) {
        return false;
      }

      const skills = p.skillsKnown || [];
      if (searchSkill.trim()) {
        const q = searchSkill.trim().toLowerCase();
        const matchesSkillOrName =
          skills.some((s) => s.name.toLowerCase().includes(q)) ||
          (p.fullName || '').toLowerCase().includes(q);
        if (!matchesSkillOrName) return false;
      }

      if (filterCategory !== 'All' && !skills.some((s) => s.category === filterCategory)) {
        return false;
      }
      if (filterLevel !== 'All' && !skills.some((s) => s.level === filterLevel)) {
        return false;
      }
      if (filterMethod === 'swap' && !skills.some((s) => s.offersSwap !== false)) {
        return false;
      }
      if (filterMethod === 'paid' && !skills.some((s) => s.offersPaid && Number(s.paidRate) > 0)) {
        return false;
      }
      return true;
    });

    return (
      <div className="space-y-6">
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
          <h2 className="text-2xl font-black">Explore Verified Students</h2>
          <div className="grid sm:grid-cols-2 lg:grid-cols-5 gap-3">
            <div className="relative lg:col-span-2">
              <Search className="w-4 h-4 text-slate-400 absolute left-3.5 top-3" />
              <input
                value={searchSkill}
                onChange={(e) => setSearchSkill(e.target.value)}
                placeholder="Search skill or student..."
                className="w-full pl-10 pr-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <input
              value={searchCity}
              onChange={(e) => setSearchCity(e.target.value)}
              placeholder="Filter by city..."
              className="px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            />
            <select
              value={filterCategory}
              onChange={(e) => setFilterCategory(e.target.value)}
              className="px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              <option value="All">All Categories</option>
              {platformConfig.categories.map((c) => (
                <option key={c} value={c}>{c}</option>
              ))}
            </select>
            <select
              value={filterMethod}
              onChange={(e) => setFilterMethod(e.target.value)}
              className="px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              <option value="All">Swap &amp; Paid</option>
              <option value="swap">Free Skill Swap</option>
              <option value="paid">Paid Learning</option>
            </select>
          </div>
        </div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-5">
          {filteredStudents.map((st) => (
            <div key={st.id} className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between">
              <div>
                <div className="flex items-center gap-3">
                  <Avatar profile={st} />
                  <div>
                    <h3 className="font-extrabold">{st.fullName}</h3>
                    <p className="text-xs text-slate-500">
                      {st.city} {st.showSchoolPublicly ? `• ${st.school}` : ''}
                    </p>
                  </div>
                </div>
                <p className="text-xs text-slate-600 dark:text-slate-300 mt-3 line-clamp-2">{st.bio}</p>

                <div className="mt-4">
                  <div className="text-[11px] font-bold uppercase text-slate-400 mb-1">Knows &amp; Teaches:</div>
                  <div className="flex flex-wrap gap-1.5">
                    {(st.skillsKnown || []).map((sk) => (
                      <Badge key={sk.id} variant="indigo">
                        {sk.name} • {sk.level}
                      </Badge>
                    ))}
                  </div>
                </div>

                <div className="mt-3">
                  <div className="text-[11px] font-bold uppercase text-slate-400 mb-1">Wants to Learn:</div>
                  <div className="flex flex-wrap gap-1.5">
                    {(st.skillsWanted || []).map((sw) => (
                      <Badge key={sw.id} variant="emerald">{sw.name}</Badge>
                    ))}
                  </div>
                </div>
              </div>

              <div className="mt-5 pt-4 border-t border-slate-100 dark:border-slate-800 flex gap-2">
                <button
                  onClick={() => navigate('student-detail', st.id)}
                  className="flex-1 py-2 rounded-xl border border-slate-300 dark:border-slate-700 text-xs font-bold hover:bg-slate-50 dark:hover:bg-slate-800"
                >
                  View Profile
                </button>
                <button
                  onClick={() => handleSendConnection(st, 'swap')}
                  className="flex-1 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700"
                >
                  Connect
                </button>
              </div>
            </div>
          ))}
        </div>
      </div>
    );
  };

  // --- PAGE 8: SMART SKILL MATCHING ---
  const renderMatchingPage = () => (
    <div className="space-y-8">
      <div>
        <h2 className="text-2xl font-black flex items-center gap-2">
          <Zap className="w-6 h-6 text-amber-500" /> Smart Skill Matching Engine
        </h2>
        <p className="text-sm text-slate-500 mt-1">
          Automatically finds students who want what you teach AND teach what you want to learn.
        </p>
      </div>

      {/* Mutual Perfect Matches */}
      <div className="space-y-4">
        <h3 className="text-lg font-extrabold text-emerald-600">
          Mutual Skill Exchange Matches ({mutualMatches.length})
        </h3>
        {mutualMatches.length === 0 ? (
          <div className="p-8 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-center text-sm text-slate-500">
            No 2-way matches found yet. Try adding more skills in{' '}
            <button onClick={() => navigate('edit-profile')} className="text-indigo-600 font-bold underline">
              Edit Profile
            </button>.
          </div>
        ) : (
          <div className="grid md:grid-cols-2 gap-5">
            {mutualMatches.map((m) => (
              <div key={m.student.id} className="p-6 rounded-3xl bg-gradient-to-br from-emerald-50/80 to-teal-50/80 dark:from-emerald-950/30 dark:to-teal-950/30 border-2 border-emerald-400/60 shadow-md">
                <div className="flex items-center justify-between mb-3">
                  <Badge variant="emerald">
                    <Sparkles className="w-3.5 h-3.5" /> Perfect Skill Match Found! ({m.matchScore}%)
                  </Badge>
                  <span className="text-xs font-bold text-slate-500">{m.student.city}</span>
                </div>
                <div className="flex items-center gap-3 mb-4">
                  <Avatar profile={m.student} size="lg" />
                  <div>
                    <h4 className="text-lg font-black">{m.student.fullName}</h4>
                    <p className="text-xs text-slate-500">{m.student.school}</p>
                  </div>
                </div>
                <div className="p-3.5 rounded-2xl bg-white/80 dark:bg-slate-900/80 space-y-1.5 text-xs">
                  <div>
                    <span className="font-bold text-emerald-700 dark:text-emerald-400">They Teach You:</span>{' '}
                    {m.theyTeachMe.map((s) => s.name).join(', ')}
                  </div>
                  <div>
                    <span className="font-bold text-indigo-700 dark:text-indigo-400">You Teach Them:</span>{' '}
                    {m.iTeachThem.map((s) => s.name).join(', ')}
                  </div>
                  <div>
                    <span className="font-bold text-slate-500">Shared Days:</span>{' '}
                    {m.overlapDays.length > 0 ? m.overlapDays.join(', ') : 'Flexible schedule'}
                  </div>
                </div>
                <div className="mt-4 flex gap-2">
                  <button
                    onClick={() => handleSendConnection(m.student, 'swap')}
                    className="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold"
                  >
                    Connect for Free Swap
                  </button>
                  <button
                    onClick={() => setSessionModalTarget(m.student)}
                    className="px-4 py-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-bold"
                  >
                    Schedule Session
                  </button>
                </div>
              </div>
            ))}
          </div>
        )}
      </div>

      {/* One-Way Mentor Matches */}
      <div className="space-y-4">
        <h3 className="text-lg font-extrabold text-indigo-600">
          One-Way Mentor Matches ({oneWayMatches.length})
        </h3>
        <div className="grid md:grid-cols-2 gap-5">
          {oneWayMatches.map((m) => (
            <div key={m.student.id} className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
              <div className="flex items-center justify-between mb-3">
                <div className="flex items-center gap-3">
                  <Avatar profile={m.student} />
                  <div>
                    <h4 className="font-bold">{m.student.fullName}</h4>
                    <p className="text-xs text-slate-500">{m.student.city}</p>
                  </div>
                </div>
                <Badge variant="indigo">Teaches {m.theyTeachMe[0]?.name}</Badge>
              </div>
              <p className="text-xs text-slate-600 dark:text-slate-300 mb-4">
                {m.paidOptions.length > 0
                  ? `Available for paid mentoring starting at ₹${m.paidOptions[0].paidRate}/session.`
                  : 'Available for learning connection.'}
              </p>
              <div className="flex gap-2">
                <button
                  onClick={() => handleSendConnection(m.student, 'paid')}
                  className="flex-1 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold"
                >
                  Connect
                </button>
                <button
                  onClick={() => setSessionModalTarget(m.student)}
                  className="flex-1 py-2 rounded-xl border border-indigo-300 dark:border-indigo-700 text-indigo-600 dark:text-indigo-300 text-xs font-bold"
                >
                  Book Paid Session
                </button>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );

  // --- PAGE 10: CONNECT & MODERATED MESSAGING ---
  const MessagesSection = () => {
    const [activeConnId, setActiveConnId] = useState(null);
    const [msgText, setMsgText] = useState('');

    const myConnections = connections.filter(
      (c) => c.fromId === currentUser.id || c.toId === currentUser.id
    );
    const acceptedConns = myConnections.filter((c) => c.status === 'accepted');
    const incomingPending = myConnections.filter(
      (c) => c.toId === currentUser.id && c.status === 'pending'
    );

    const activeConn = acceptedConns.find((c) => c.id === activeConnId) || acceptedConns[0] || null;
    const chatPartner = activeConn
      ? profiles.find((p) => p.id === (activeConn.fromId === currentUser.id ? activeConn.toId : activeConn.fromId))
      : null;

    const chatMessages = activeConn
      ? messages
          .filter((m) => m.connectionId === activeConn.id)
          .sort((a, b) => new Date(a.createdAt) - new Date(b.createdAt))
      : [];

    const handleSendMessage = async (e) => {
      e.preventDefault();
      if (!msgText.trim() || !activeConn || !firebaseUser) return;

      const modResult = moderateMessageContent(msgText);
      if (!modResult.safe) {
        showToast(modResult.reason, 'error');
        return;
      }

      try {
        await addDoc(pubCol('messages'), {
          connectionId: activeConn.id,
          senderId: currentUser.id,
          senderName: currentUser.fullName,
          text: msgText.trim(),
          createdAt: new Date().toISOString()
        });
        if (chatPartner) {
          await sendNotification(
            chatPartner.id,
            'message',
            `New Message from ${currentUser.fullName}`,
            msgText.trim().slice(0, 60),
            'messages'
          );
        }
        setMsgText('');
      } catch (err) {
        console.error(err);
        showToast('Failed to send message.', 'error');
      }
    };

    return (
      <div className="space-y-6">
        {/* Incoming Connection Requests */}
        {incomingPending.length > 0 && (
          <div className="p-5 rounded-3xl bg-amber-50/70 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 space-y-3">
            <h3 className="font-extrabold text-sm text-amber-900 dark:text-amber-300">
              Incoming Connection Requests ({incomingPending.length})
            </h3>
            {incomingPending.map((conn) => {
              const sender = profiles.find((p) => p.id === conn.fromId);
              return (
                <div key={conn.id} className="p-3.5 rounded-2xl bg-white dark:bg-slate-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                  <div className="flex items-center gap-3">
                    <Avatar profile={sender} size="sm" />
                    <div>
                      <div className="font-bold text-sm">{sender?.fullName || 'Student'}</div>
                      <div className="text-xs text-slate-500">{conn.note}</div>
                    </div>
                  </div>
                  <div className="flex gap-2">
                    <button
                      onClick={() => handleUpdateConnectionStatus(conn, 'accepted')}
                      className="px-3.5 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-bold"
                    >
                      Accept
                    </button>
                    <button
                      onClick={() => handleUpdateConnectionStatus(conn, 'rejected')}
                      className="px-3.5 py-1.5 rounded-xl bg-rose-100 text-rose-700 text-xs font-bold"
                    >
                      Decline
                    </button>
                  </div>
                </div>
              );
            })}
          </div>
        )}

        {/* Chat Interface */}
        <div className="grid md:grid-cols-3 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-hidden min-h-[460px]">
          <div className="border-r border-slate-200 dark:border-slate-800 p-4 space-y-2">
            <h3 className="font-extrabold text-sm px-2 mb-3">Connected Students ({acceptedConns.length})</h3>
            {acceptedConns.length === 0 ? (
              <p className="text-xs text-slate-500 px-2">
                No active connections yet. Connect with students from Explore or Smart Matches!
              </p>
            ) : (
              acceptedConns.map((conn) => {
                const other = profiles.find(
                  (p) => p.id === (conn.fromId === currentUser.id ? conn.toId : conn.fromId)
                );
                const selected = activeConn?.id === conn.id;
                return (
                  <button
                    key={conn.id}
                    onClick={() => setActiveConnId(conn.id)}
                    className={`w-full p-3 rounded-2xl flex items-center gap-3 text-left transition ${
                      selected ? 'bg-indigo-50 dark:bg-indigo-950/50 border border-indigo-200 dark:border-indigo-800' : 'hover:bg-slate-50 dark:hover:bg-slate-800'
                    }`}
                  >
                    <Avatar profile={other} size="sm" />
                    <div className="overflow-hidden">
                      <div className="font-bold text-sm truncate">{other?.fullName}</div>
                      <div className="text-[11px] text-slate-500 truncate">{other?.school}</div>
                    </div>
                  </button>
                );
              })
            )}
          </div>

          <div className="md:col-span-2 flex flex-col justify-between">
            {activeConn && chatPartner ? (
              <>
                <div className="p-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                  <div className="flex items-center gap-2.5">
                    <Avatar profile={chatPartner} size="sm" />
                    <div>
                      <div className="font-bold text-sm">{chatPartner.fullName}</div>
                      <div className="text-[11px] text-emerald-600 font-semibold flex items-center gap-1">
                        <ShieldCheck className="w-3 h-3" /> Safe Moderated Chat Active
                      </div>
                    </div>
                  </div>
                  <button
                    onClick={() => setSessionModalTarget(chatPartner)}
                    className="px-3 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-bold"
                  >
                    + Request Session
                  </button>
                </div>

                <div className="p-4 space-y-3 overflow-y-auto max-h-80 flex-1">
                  {chatMessages.length === 0 ? (
                    <p className="text-center text-xs text-slate-400 py-10">
                      Say hello! Personal phone numbers &amp; unsafe links are automatically filtered for student safety.
                    </p>
                  ) : (
                    chatMessages.map((m) => {
                      const mine = m.senderId === currentUser.id;
                      return (
                        <div key={m.id} className={`flex ${mine ? 'justify-end' : 'justify-start'}`}>
                          <div
                            className={`max-w-xs sm:max-w-md px-4 py-2.5 rounded-2xl text-sm ${
                              mine
                                ? 'bg-indigo-600 text-white rounded-br-sm'
                                : 'bg-slate-100 dark:bg-slate-800 text-slate-900 dark:text-slate-100 rounded-bl-sm'
                            }`}
                          >
                            {m.text}
                          </div>
                        </div>
                      );
                    })
                  )}
                </div>

                <form onSubmit={handleSendMessage} className="p-3 border-t border-slate-200 dark:border-slate-800 flex gap-2">
                  <input
                    value={msgText}
                    onChange={(e) => setMsgText(e.target.value)}
                    placeholder="Type a safe message..."
                    className="flex-1 px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none"
                  />
                  <button type="submit" className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white font-bold">
                    <Send className="w-4 h-4" />
                  </button>
                </form>
              </>
            ) : (
              <div className="flex items-center justify-center h-full p-8 text-center text-sm text-slate-400">
                Select a connected student to start chatting safely.
              </div>
            )}
          </div>
        </div>
      </div>
    );
  };

  // --- PAGE 11: LEARNING SESSIONS ---
  const renderSessionsPage = () => {
    const mySessions = sessions
      .filter((s) => s.studentId === currentUser.id || s.teacherId === currentUser.id)
      .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

    const handleSessionStatus = async (sess, status) => {
      if (!firebaseUser) return;
      try {
        await updateDoc(pubDoc('sessions', sess.id), { status });
        const otherId = sess.teacherId === currentUser.id ? sess.studentId : sess.teacherId;
        await sendNotification(
          otherId,
          'session',
          `Session ${status.toUpperCase()}`,
          `${currentUser.fullName} marked your ${sess.skill} session as ${status}.`,
          'sessions'
        );
        showToast(`Session updated to ${status}.`);
      } catch (err) {
        console.error(err);
      }
    };

    return (
      <div className="space-y-6">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <div>
            <h2 className="text-2xl font-black">Learning Sessions</h2>
            <p className="text-sm text-slate-500">Manage upcoming skill exchanges, paid lessons, and feedback.</p>
          </div>
          <button
            onClick={() => navigate('explore')}
            className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold"
          >
            + Find Mentor to Book
          </button>
        </div>

        {mySessions.length === 0 ? (
          <div className="p-10 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-center text-sm text-slate-500">
            No learning sessions scheduled yet.
          </div>
        ) : (
          <div className="grid md:grid-cols-2 gap-4">
            {mySessions.map((sess) => {
              const isTeacher = sess.teacherId === currentUser.id;
              const partnerName = isTeacher ? sess.studentName : sess.teacherName;
              const alreadyReviewed = reviews.some(
                (r) => r.sessionId === sess.id && r.reviewerId === currentUser.id
              );

              return (
                <div key={sess.id} className="p-5 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm space-y-3">
                  <div className="flex items-center justify-between">
                    <Badge variant={sess.method === 'swap' ? 'emerald' : 'amber'}>
                      {sess.method === 'swap' ? 'Free Skill Swap' : `Paid • ₹${sess.price}`}
                    </Badge>
                    <Badge
                      variant={
                        sess.status === 'completed'
                          ? 'emerald'
                          : sess.status === 'accepted'
                          ? 'indigo'
                          : sess.status === 'cancelled'
                          ? 'rose'
                          : 'amber'
                      }
                    >
                      {sess.status.toUpperCase()}
                    </Badge>
                  </div>

                  <div>
                    <h3 className="text-lg font-extrabold">{sess.skill}</h3>
                    <p className="text-xs text-slate-500">
                      {isTeacher ? 'Student:' : 'Mentor:'} <strong>{partnerName}</strong> • {sess.date} at {sess.time}
                    </p>
                  </div>

                  {sess.method === 'paid' && (
                    <div className="text-xs font-semibold text-slate-500">
                      Payment Status:{' '}
                      <span className={sess.paymentStatus === 'paid' ? 'text-emerald-600' : 'text-amber-600'}>
                        {(sess.paymentStatus || 'unpaid').toUpperCase()}
                      </span>
                    </div>
                  )}

                  <div className="pt-2 flex flex-wrap gap-2">
                    {isTeacher && sess.status === 'pending' && (
                      <>
                        <button
                          onClick={() => handleSessionStatus(sess, 'accepted')}
                          className="px-3.5 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-bold"
                        >
                          Accept
                        </button>
                        <button
                          onClick={() => handleSessionStatus(sess, 'cancelled')}
                          className="px-3.5 py-1.5 rounded-xl bg-rose-100 text-rose-700 text-xs font-bold"
                        >
                          Decline
                        </button>
                      </>
                    )}

                    {!isTeacher && sess.method === 'paid' && sess.paymentStatus !== 'paid' && sess.status !== 'cancelled' && (
                      <button
                        onClick={() => setCheckoutSession(sess)}
                        className="px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-bold"
                      >
                        Pay ₹{sess.price} (Test Mode)
                      </button>
                    )}

                    {sess.status === 'accepted' && (
                      <button
                        onClick={() => handleSessionStatus(sess, 'completed')}
                        className="px-3.5 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-bold"
                      >
                        Mark Completed
                      </button>
                    )}

                    {sess.status === 'completed' && !alreadyReviewed && (
                      <button
                        onClick={() => setReviewModalSession(sess)}
                        className="px-3.5 py-1.5 rounded-xl bg-amber-500 text-white text-xs font-bold flex items-center gap-1"
                      >
                        <Star className="w-3.5 h-3.5" /> Leave Review
                      </button>
                    )}

                    {(sess.status === 'pending' || sess.status === 'accepted') && (
                      <button
                        onClick={() => handleSessionStatus(sess, 'cancelled')}
                        className="px-3 py-1.5 rounded-xl border border-slate-300 dark:border-slate-700 text-xs font-semibold"
                      >
                        Cancel
                      </button>
                    )}
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </div>
    );
  };

  // --- PAGE 12: PAID LEARNING & TRANSACTIONS ---
  const renderPaidLearningPage = () => {
    const myTx = transactions.filter(
      (t) => t.studentId === currentUser.id || t.teacherId === currentUser.id
    );
    const paidMentors = profiles.filter(
      (p) =>
        p.id !== currentUser.id &&
        p.role === 'student' &&
        p.status === 'active' &&
        (p.skillsKnown || []).some((s) => s.offersPaid && Number(s.paidRate) > 0)
    );

    const handleRefundRequest = async (tx) => {
      if (!firebaseUser) return;
      try {
        await updateDoc(pubDoc('transactions', tx.id), { status: 'refunded' });
        showToast('Refund processed in Test Mode.');
      } catch (err) {
        console.error(err);
      }
    };

    return (
      <div className="space-y-6">
        <div className="p-6 rounded-3xl bg-gradient-to-r from-slate-900 to-indigo-950 text-white flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <Badge variant="amber">Test Mode Payment Gateway Active</Badge>
            <h2 className="text-2xl font-black mt-2">Paid Learning &amp; Transparent Earnings</h2>
            <p className="text-xs text-slate-300 mt-1">
              Platform commission is {platformConfig.commissionPercent}%. Minors require Guardian approval before checkout.
            </p>
          </div>
          <div className="p-4 rounded-2xl bg-white/10 text-xs space-y-1">
            <div className="font-bold">Example Breakdown (₹200 session):</div>
            <div>Teacher Receives: ₹{Math.round(200 * (1 - platformConfig.commissionPercent / 100))}</div>
            <div>Platform Fee ({platformConfig.commissionPercent}%): ₹{Math.round(200 * (platformConfig.commissionPercent / 100))}</div>
          </div>
        </div>

        {/* Paid Mentors */}
        <div>
          <h3 className="text-lg font-extrabold mb-3">Available Paid Mentors</h3>
          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-4">
            {paidMentors.map((mentor) => {
              const paidSkills = (mentor.skillsKnown || []).filter((s) => s.offersPaid && Number(s.paidRate) > 0);
              return (
                <div key={mentor.id} className="p-5 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-3">
                  <div className="flex items-center gap-3">
                    <Avatar profile={mentor} />
                    <div>
                      <h4 className="font-bold">{mentor.fullName}</h4>
                      <p className="text-xs text-slate-500">{mentor.city}</p>
                    </div>
                  </div>
                  <div className="space-y-1.5">
                    {paidSkills.map((sk) => (
                      <div key={sk.id} className="flex items-center justify-between text-xs p-2 rounded-xl bg-slate-50 dark:bg-slate-800">
                        <span className="font-semibold">{sk.name} ({sk.level})</span>
                        <span className="font-black text-indigo-600">₹{sk.paidRate}</span>
                      </div>
                    ))}
                  </div>
                  <button
                    onClick={() => setSessionModalTarget(mentor)}
                    className="w-full py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700"
                  >
                    Book Paid Session
                  </button>
                </div>
              );
            })}
          </div>
        </div>

        {/* Transaction History */}
        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
          <h3 className="text-lg font-extrabold mb-4">Transaction History</h3>
          {myTx.length === 0 ? (
            <p className="text-sm text-slate-500">No paid transactions recorded yet.</p>
          ) : (
            <div className="overflow-x-auto">
              <table className="w-full text-left text-xs">
                <thead>
                  <tr className="border-b border-slate-200 dark:border-slate-800 text-slate-400 uppercase">
                    <th className="py-2">Skill</th>
                    <th className="py-2">Total</th>
                    <th className="py-2">Teacher Net</th>
                    <th className="py-2">Commission</th>
                    <th className="py-2">Status</th>
                    <th className="py-2">Action</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-100 dark:divide-slate-800">
                  {myTx.map((tx) => (
                    <tr key={tx.id}>
                      <td className="py-3 font-bold">{tx.skill}</td>
                      <td className="py-3">₹{tx.amount}</td>
                      <td className="py-3 text-emerald-600 font-semibold">₹{tx.teacherEarnings}</td>
                      <td className="py-3">₹{tx.commission}</td>
                      <td className="py-3">
                        <Badge variant={tx.status === 'paid' ? 'emerald' : 'rose'}>{tx.status}</Badge>
                      </td>
                      <td className="py-3">
                        {tx.status === 'paid' && tx.studentId === currentUser.id && (
                          <button
                            onClick={() => handleRefundRequest(tx)}
                            className="text-rose-600 font-bold hover:underline"
                          >
                            Request Refund
                          </button>
                        )}
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          )}
        </div>
      </div>
    );
  };

  // --- PAGE 13: NOTIFICATIONS ---
  const renderNotificationsPage = () => {
    const markAllRead = async () => {
      if (!firebaseUser) return;
      for (const n of myNotifications.filter((x) => !x.read)) {
        await updateDoc(pubDoc('notifications', n.id), { read: true });
      }
      showToast('All notifications marked as read.');
    };

    return (
      <div className="max-w-3xl mx-auto space-y-4">
        <div className="flex items-center justify-between">
          <h2 className="text-2xl font-black">Notifications ({unreadNotifCount} unread)</h2>
          {unreadNotifCount > 0 && (
            <button onClick={markAllRead} className="text-xs font-bold text-indigo-600 hover:underline">
              Mark all as read
            </button>
          )}
        </div>
        {myNotifications.length === 0 ? (
          <div className="p-10 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-center text-sm text-slate-500">
            You&apos;re all caught up! No notifications yet.
          </div>
        ) : (
          myNotifications.map((n) => (
            <div
              key={n.id}
              onClick={async () => {
                if (!n.read && firebaseUser) {
                  await updateDoc(pubDoc('notifications', n.id), { read: true });
                }
                if (n.linkPage) navigate(n.linkPage);
              }}
              className={`p-4 rounded-2xl border cursor-pointer transition ${
                n.read
                  ? 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800'
                  : 'bg-indigo-50/70 dark:bg-indigo-950/30 border-indigo-300 dark:border-indigo-800'
              }`}
            >
              <div className="flex items-center justify-between">
                <span className="font-bold text-sm">{n.title}</span>
                <span className="text-[11px] text-slate-400">{formatDate(n.createdAt)}</span>
              </div>
              <p className="text-xs text-slate-600 dark:text-slate-300 mt-1">{n.message}</p>
            </div>
          ))
        )}
      </div>
    );
  };

  // --- PAGE 14: SETTINGS & GUARDIAN SAFETY ---
  const renderSettingsPage = () => {
    const approveGuardianConsent = async () => {
      const updated = { ...currentUser, guardianApproved: true };
      setProfiles((prev) => prev.map((p) => (p.id === currentUser.id ? updated : p)));
      if (firebaseUser) {
        await updateDoc(pubDoc('profiles', currentUser.id), { guardianApproved: true });
      }
      showToast('Parent/Guardian approval confirmed! All features unlocked.');
    };

    const unblockUser = async (uid) => {
      const updatedBlocked = (currentUser.blockedUsers || []).filter((id) => id !== uid);
      setProfiles((prev) =>
        prev.map((p) => (p.id === currentUser.id ? { ...p, blockedUsers: updatedBlocked } : p))
      );
      if (firebaseUser) {
        await updateDoc(pubDoc('profiles', currentUser.id), { blockedUsers: updatedBlocked });
      }
      showToast('User unblocked.');
    };

    return (
      <div className="max-w-3xl mx-auto space-y-6">
        <h2 className="text-2xl font-black">Account &amp; Child-Safety Settings</h2>

        {currentUser.isMinor && (
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-3">
            <h3 className="font-extrabold flex items-center gap-2">
              <ShieldCheck className="w-5 h-5 text-emerald-600" /> Guardian Consent Status
            </h3>
            <p className="text-xs text-slate-500">
              Guardian: <strong>{currentUser.guardianName}</strong> ({currentUser.guardianContact})
            </p>
            {currentUser.guardianApproved ? (
              <Badge variant="emerald">Guardian Consent Verified &amp; Active</Badge>
            ) : (
              <button
                onClick={approveGuardianConsent}
                className="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold"
              >
                Confirm Parent/Guardian Approval Now
              </button>
            )}
          </div>
        )}

        <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-3">
          <h3 className="font-extrabold">Blocked Users ({(currentUser.blockedUsers || []).length})</h3>
          {(currentUser.blockedUsers || []).length === 0 ? (
            <p className="text-xs text-slate-500">You haven&apos;t blocked anyone.</p>
          ) : (
            currentUser.blockedUsers.map((uid) => {
              const p = profiles.find((x) => x.id === uid);
              return (
                <div key={uid} className="flex items-center justify-between text-xs p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800">
                  <span>{p?.fullName || uid}</span>
                  <button onClick={() => unblockUser(uid)} className="text-indigo-600 font-bold">
                    Unblock
                  </button>
                </div>
              );
            })
          )}
        </div>
      </div>
    );
  };

  // --- PAGE 15: ADMIN DASHBOARD ---
  const AdminDashboardSection = () => {
    const [newCategory, setNewCategory] = useState('');
    const [feeInput, setFeeInput] = useState(platformConfig.registrationFee);
    const [commInput, setCommInput] = useState(platformConfig.commissionPercent);

    if (currentUser?.role !== 'admin') {
      return (
        <div className="p-10 rounded-3xl bg-white dark:bg-slate-900 border border-rose-300 text-center space-y-3">
          <Lock className="w-10 h-10 text-rose-600 mx-auto" />
          <h3 className="text-xl font-bold">Restricted Admin Area</h3>
          <p className="text-sm text-slate-500">Only authorized administrators can view this control center.</p>
        </div>
      );
    }

    const students = profiles.filter((p) => p.role === 'student');
    const activeCount = students.filter((s) => s.status === 'active').length;
    const totalSkillsCount = students.reduce((acc, s) => acc + (s.skillsKnown?.length || 0), 0);
    const swapSessions = sessions.filter((s) => s.method === 'swap').length;
    const paidSessionsCount = sessions.filter((s) => s.method === 'paid').length;
    const platformRevenue = transactions
      .filter((t) => t.status === 'paid')
      .reduce((acc, t) => acc + Number(t.commission || 0), 0);

    const pieData = [
      { name: 'Free Swaps', value: Math.max(1, swapSessions) },
      { name: 'Paid Sessions', value: paidSessionsCount }
    ];

    const toggleUserStatus = async (student) => {
      const nextStatus = student.status === 'active' ? 'suspended' : 'active';
      setProfiles((prev) => prev.map((p) => (p.id === student.id ? { ...p, status: nextStatus } : p)));
      if (firebaseUser) {
        await updateDoc(pubDoc('profiles', student.id), { status: nextStatus });
      }
      showToast(`${student.fullName} is now ${nextStatus}.`);
    };

    const savePlatformConfig = async () => {
      const updated = {
        ...platformConfig,
        registrationFee: Number(feeInput) || 0,
        commissionPercent: Math.min(50, Math.max(0, Number(commInput) || 0))
      };
      setPlatformConfig(updated);
      if (firebaseUser) {
        await setDoc(pubDoc('platform_config', 'settings'), updated);
      }
      showToast('Platform fees & commission updated!');
    };

    const addCategory = async () => {
      if (!newCategory.trim()) return;
      const updatedCats = Array.from(new Set([...platformConfig.categories, newCategory.trim()]));
      const updated = { ...platformConfig, categories: updatedCats };
      setPlatformConfig(updated);
      setNewCategory('');
      if (firebaseUser) {
        await setDoc(pubDoc('platform_config', 'settings'), updated);
      }
      showToast('Category added!');
    };

    return (
      <div className="space-y-6">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <div>
            <Badge variant="amber">Administrator Control Center</Badge>
            <h2 className="text-2xl font-black mt-1">Platform Operations &amp; Safety</h2>
          </div>
          <div className="flex flex-wrap gap-2">
            {['overview', 'students', 'categories', 'payments', 'reports'].map((tab) => (
              <button
                key={tab}
                onClick={() => setAdminTab(tab)}
                className={`px-3.5 py-2 rounded-xl text-xs font-bold capitalize ${
                  adminTab === tab
                    ? 'bg-indigo-600 text-white'
                    : 'bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800'
                }`}
              >
                {tab}
              </button>
            ))}
          </div>
        </div>

        {/* Top KPI Cards */}
        <div className="grid grid-cols-2 lg:grid-cols-6 gap-3">
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">TOTAL USERS</div>
            <div className="text-2xl font-black mt-1">{students.length}</div>
          </div>
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">ACTIVE</div>
            <div className="text-2xl font-black text-emerald-600 mt-1">{activeCount}</div>
          </div>
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">TOTAL SKILLS</div>
            <div className="text-2xl font-black text-indigo-600 mt-1">{totalSkillsCount}</div>
          </div>
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">SKILL SWAPS</div>
            <div className="text-2xl font-black text-violet-600 mt-1">{swapSessions}</div>
          </div>
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">PAID SESSIONS</div>
            <div className="text-2xl font-black text-amber-500 mt-1">{paidSessionsCount}</div>
          </div>
          <div className="p-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
            <div className="text-[11px] font-bold text-slate-400">REVENUE</div>
            <div className="text-2xl font-black text-emerald-600 mt-1">₹{platformRevenue}</div>
          </div>
        </div>

        {adminTab === 'overview' && (
          <div className="grid md:grid-cols-2 gap-6">
            <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
              <h3 className="font-extrabold mb-3">Learning Mode Distribution</h3>
              <div className="h-56">
                <ResponsiveContainer width="100%" height="100%">
                  <PieChart>
                    <Pie data={pieData} dataKey="value" nameKey="name" outerRadius={80} label>
                      <Cell fill="#10b981" />
                      <Cell fill="#6366f1" />
                    </Pie>
                    <Tooltip />
                  </PieChart>
                </ResponsiveContainer>
              </div>
            </div>
            <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-3">
              <h3 className="font-extrabold">Quick Admin Actions</h3>
              <p className="text-xs text-slate-500">
                Manage student accounts, verify schools, configure platform commission, or review safety reports using the tabs above.
              </p>
              {students.length === 0 && (
                <button
                  onClick={seedStarterCommunity}
                  className="px-4 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold"
                >
                  Seed Sample Students for Testing
                </button>
              )}
            </div>
          </div>
        )}

        {adminTab === 'students' && (
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-x-auto">
            <h3 className="font-extrabold mb-4">Registered Students &amp; School Verification</h3>
            <table className="w-full text-left text-xs">
              <thead>
                <tr className="border-b border-slate-200 dark:border-slate-800 text-slate-400 uppercase">
                  <th className="py-2">Student</th>
                  <th className="py-2">Verified School</th>
                  <th className="py-2">City / Age</th>
                  <th className="py-2">Status</th>
                  <th className="py-2">Moderation</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100 dark:divide-slate-800">
                {students.map((st) => (
                  <tr key={st.id}>
                    <td className="py-3 font-bold">{st.fullName} ({st.email})</td>
                    <td className="py-3">{st.school}</td>
                    <td className="py-3">{st.city} • {st.age} yrs</td>
                    <td className="py-3">
                      <Badge variant={st.status === 'active' ? 'emerald' : 'rose'}>{st.status}</Badge>
                    </td>
                    <td className="py-3">
                      <button
                        onClick={() => toggleUserStatus(st)}
                        className="px-3 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 font-bold hover:bg-rose-100 hover:text-rose-700"
                      >
                        {st.status === 'active' ? 'Suspend' : 'Activate'}
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}

        {adminTab === 'categories' && (
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4">
            <h3 className="font-extrabold">Manage Skill Categories</h3>
            <div className="flex gap-2 max-w-md">
              <input
                value={newCategory}
                onChange={(e) => setNewCategory(e.target.value)}
                placeholder="New skill category..."
                className="flex-1 px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
              <button onClick={addCategory} className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold">
                Add
              </button>
            </div>
            <div className="flex flex-wrap gap-2">
              {platformConfig.categories.map((cat) => (
                <Badge key={cat} variant="indigo">{cat}</Badge>
              ))}
            </div>
          </div>
        )}

        {adminTab === 'payments' && (
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-4 max-w-lg">
            <h3 className="font-extrabold">Registration &amp; Commission Settings</h3>
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">
                Student Registration Fee (₹0 = Free)
              </label>
              <input
                type="number"
                min="0"
                value={feeInput}
                onChange={(e) => setFeeInput(e.target.value)}
                className="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">
                Platform Commission Percentage (%)
              </label>
              <input
                type="number"
                min="0"
                max="50"
                value={commInput}
                onChange={(e) => setCommInput(e.target.value)}
                className="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <button onClick={savePlatformConfig} className="px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold">
              Save Configuration
            </button>
          </div>
        )}

        {adminTab === 'reports' && (
          <div className="p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 space-y-3">
            <h3 className="font-extrabold">Safety Reports &amp; Complaints ({reports.length})</h3>
            {reports.length === 0 ? (
              <p className="text-xs text-slate-500">No safety reports filed.</p>
            ) : (
              reports.map((rep) => (
                <div key={rep.id} className="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800 flex items-center justify-between text-xs">
                  <div>
                    <div className="font-bold">Reported: {rep.targetName} (by {rep.reporterName})</div>
                    <div className="text-slate-500 mt-0.5">Reason: {rep.reason}</div>
                  </div>
                  <Badge variant={rep.status === 'resolved' ? 'emerald' : 'rose'}>{rep.status}</Badge>
                </div>
              ))
            )}
          </div>
        )}
      </div>
    );
  };

  // ============================================================================
  // 6. MODALS (BOOK SESSION, TEST CHECKOUT, REVIEW, REPORT)
  // ============================================================================
  const BookSessionModal = () => {
    const teacher = sessionModalTarget;
    const availableSkills = teacher?.skillsKnown || [];
    const [skillName, setSkillName] = useState(availableSkills[0]?.name || '');
    const [method, setMethod] = useState('swap');
    const [date, setDate] = useState('');
    const [time, setTime] = useState('5:30 PM');

    if (!teacher) return null;
    const selectedSkillObj = availableSkills.find((s) => s.name === skillName) || availableSkills[0];
    const price = method === 'paid' ? Number(selectedSkillObj?.paidRate || 200) : 0;

    const handleCreateSession = async (e) => {
      e.preventDefault();
      if (!date) {
        showToast('Please select a session date.', 'error');
        return;
      }
      if (method === 'paid' && currentUser.isMinor && !currentUser.guardianApproved) {
        showToast('Guardian approval is required before booking paid sessions.', 'error');
        return;
      }

      const sessionData = {
        studentId: currentUser.id,
        studentName: currentUser.fullName,
        teacherId: teacher.id,
        teacherName: teacher.fullName,
        skill: skillName || 'General Mentoring',
        method,
        price,
        date,
        time,
        status: 'pending',
        paymentStatus: method === 'paid' ? 'unpaid' : 'free',
        createdAt: new Date().toISOString()
      };

      if (firebaseUser) {
        await addDoc(pubCol('sessions'), sessionData);
        await sendNotification(
          teacher.id,
          'session',
          'New Session Request',
          `${currentUser.fullName} requested a ${method === 'swap' ? 'Free Swap' : 'Paid'} session for ${sessionData.skill}.`,
          'sessions'
        );
      }
      setSessionModalTarget(null);
      navigate('sessions');
      showToast('Learning session requested!');
    };

    return (
      <Modal isOpen={!!teacher} onClose={() => setSessionModalTarget(null)} title={`Book Session with ${teacher.fullName}`}>
        <form onSubmit={handleCreateSession} className="space-y-4">
          <div>
            <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Select Skill</label>
            <select
              value={skillName}
              onChange={(e) => setSkillName(e.target.value)}
              className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              {availableSkills.map((s) => (
                <option key={s.id} value={s.name}>
                  {s.name} ({s.level})
                </option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Learning Method</label>
            <select
              value={method}
              onChange={(e) => setMethod(e.target.value)}
              className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
            >
              <option value="swap">Free Skill Exchange (₹0)</option>
              <option value="paid">Paid Session (₹{selectedSkillObj?.paidRate || 200})</option>
            </select>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Date</label>
              <input
                type="date"
                required
                value={date}
                onChange={(e) => setDate(e.target.value)}
                className="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-bold uppercase text-slate-500 mb-1">Time</label>
              <input
                type="text"
                value={time}
                onChange={(e) => setTime(e.target.value)}
                className="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
              />
            </div>
          </div>
          <button type="submit" className="w-full py-3 rounded-xl bg-indigo-600 text-white font-bold text-sm">
            Confirm Session Request
          </button>
        </form>
      </Modal>
    );
  };

  const CheckoutModal = () => {
    if (!checkoutSession) return null;
    const total = Number(checkoutSession.price || 0);
    const commission = Math.round((total * platformConfig.commissionPercent) / 100);
    const teacherEarnings = total - commission;

    const completeTestPayment = async () => {
      if (!firebaseUser) return;
      await updateDoc(pubDoc('sessions', checkoutSession.id), { paymentStatus: 'paid', status: 'accepted' });
      await addDoc(pubCol('transactions'), {
        sessionId: checkoutSession.id,
        studentId: currentUser.id,
        teacherId: checkoutSession.teacherId,
        skill: checkoutSession.skill,
        amount: total,
        commission,
        teacherEarnings,
        status: 'paid',
        createdAt: new Date().toISOString()
      });
      await sendNotification(
        checkoutSession.teacherId,
        'payment',
        'Paid Session Confirmed!',
        `${currentUser.fullName} completed payment of ₹${total} for ${checkoutSession.skill}.`,
        'paid-learning'
      );
      setCheckoutSession(null);
      showToast('Test Mode payment successful!');
    };

    return (
      <Modal isOpen={!!checkoutSession} onClose={() => setCheckoutSession(null)} title="Guardian-Approved Checkout (Test Mode)">
        <div className="space-y-4 text-sm">
          <div className="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800 space-y-2">
            <div className="flex justify-between">
              <span>Skill Session ({checkoutSession.skill})</span>
              <span className="font-bold">₹{total}</span>
            </div>
            <div className="flex justify-between text-xs text-slate-500">
              <span>Teacher Receives</span>
              <span>₹{teacherEarnings}</span>
            </div>
            <div className="flex justify-between text-xs text-slate-500">
              <span>Platform Fee ({platformConfig.commissionPercent}%)</span>
              <span>₹{commission}</span>
            </div>
          </div>
          <button
            onClick={completeTestPayment}
            className="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold"
          >
            Authorize &amp; Pay ₹{total} (Test Mode)
          </button>
        </div>
      </Modal>
    );
  };

  const ReviewModal = () => {
    const [rating, setRating] = useState(5);
    const [comment, setComment] = useState('');
    if (!reviewModalSession) return null;

    const targetId =
      reviewModalSession.teacherId === currentUser.id
        ? reviewModalSession.studentId
        : reviewModalSession.teacherId;

    const submitReview = async (e) => {
      e.preventDefault();
      if (!firebaseUser) return;
      await addDoc(pubCol('reviews'), {
        sessionId: reviewModalSession.id,
        reviewerId: currentUser.id,
        reviewerName: currentUser.fullName,
        targetUserId: targetId,
        rating,
        comment: comment.trim() || 'Great learning session!',
        hidden: false,
        createdAt: new Date().toISOString()
      });
      setReviewModalSession(null);
      showToast('Thank you for your feedback!');
    };

    return (
      <Modal isOpen={!!reviewModalSession} onClose={() => setReviewModalSession(null)} title="Rate Your Learning Session">
        <form onSubmit={submitReview} className="space-y-4">
          <div className="flex gap-2">
            {[1, 2, 3, 4, 5].map((star) => (
              <button
                key={star}
                type="button"
                onClick={() => setRating(star)}
                className={`px-3 py-2 rounded-xl font-bold text-sm ${
                  rating >= star ? 'bg-amber-400 text-slate-900' : 'bg-slate-100 dark:bg-slate-800'
                }`}
              >
                {star} ★
              </button>
            ))}
          </div>
          <textarea
            rows={3}
            required
            value={comment}
            onChange={(e) => setComment(e.target.value)}
            placeholder="Share how the teaching & communication went..."
            className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
          />
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-bold text-sm">
            Submit Review
          </button>
        </form>
      </Modal>
    );
  };

  const ReportModal = () => {
    const [reason, setReason] = useState('');
    if (!reportModalTarget) return null;

    const submitReport = async (e) => {
      e.preventDefault();
      if (!firebaseUser || !reason.trim()) return;
      await addDoc(pubCol('reports'), {
        reporterId: currentUser.id,
        reporterName: currentUser.fullName,
        targetId: reportModalTarget.id,
        targetName: reportModalTarget.fullName,
        reason: reason.trim(),
        status: 'open',
        createdAt: new Date().toISOString()
      });
      setReportModalTarget(null);
      showToast('Safety report submitted to Admin.');
    };

    return (
      <Modal isOpen={!!reportModalTarget} onClose={() => setReportModalTarget(null)} title={`Report ${reportModalTarget.fullName}`}>
        <form onSubmit={submitReport} className="space-y-4">
          <textarea
            rows={3}
            required
            value={reason}
            onChange={(e) => setReason(e.target.value)}
            placeholder="Describe the safety concern or fake profile issue..."
            className="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"
          />
          <button type="submit" className="w-full py-2.5 rounded-xl bg-rose-600 text-white font-bold text-sm">
            Submit Safety Report
          </button>
        </form>
      </Modal>
    );
  };

  // ============================================================================
  // 7. APP SHELL & PAGE ROUTER
  // ============================================================================
  const navItems =
    currentUser?.role === 'admin'
      ? [
          { id: 'admin', label: 'Admin Panel', icon: Shield },
          { id: 'explore', label: 'Explore Students', icon: Compass },
          { id: 'notifications', label: 'Notifications', icon: Bell }
        ]
      : [
          { id: 'dashboard', label: 'Dashboard', icon: BookOpen },
          { id: 'explore', label: 'Explore', icon: Compass },
          { id: 'matching', label: 'Smart Matches', icon: Zap },
          { id: 'messages', label: 'Messages', icon: MessageSquare },
          { id: 'sessions', label: 'Sessions', icon: Calendar },
          { id: 'paid-learning', label: 'Paid Learning', icon: CreditCard },
          { id: 'my-profile', label: 'My Profile', icon: Users },
          { id: 'notifications', label: 'Alerts', icon: Bell },
          { id: 'settings', label: 'Settings', icon: Settings }
        ];

  const renderAuthenticatedShell = () => {
    const selectedStudent = profiles.find((p) => p.id === selectedStudentId);

    let activeContent = null;
    switch (page) {
      case 'dashboard':
        activeContent = renderDashboardPage();
        break;
      case 'my-profile':
        activeContent = renderProfileView(currentUser, true);
        break;
      case 'edit-profile':
        activeContent = <EditProfileSection />;
        break;
      case 'explore':
        activeContent = <ExploreSection />;
        break;
      case 'matching':
        activeContent = renderMatchingPage();
        break;
      case 'student-detail':
        activeContent = renderProfileView(selectedStudent, false);
        break;
      case 'messages':
        activeContent = <MessagesSection />;
        break;
      case 'sessions':
        activeContent = renderSessionsPage();
        break;
      case 'paid-learning':
        activeContent = renderPaidLearningPage();
        break;
      case 'notifications':
        activeContent = renderNotificationsPage();
        break;
      case 'settings':
        activeContent = renderSettingsPage();
        break;
      case 'admin':
        activeContent = <AdminDashboardSection />;
        break;
      default:
        activeContent = currentUser.role === 'admin' ? <AdminDashboardSection /> : renderDashboardPage();
    }

    return (
      <div className="min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100 flex flex-col lg:flex-row">
        {/* Desktop Sidebar */}
        <aside className="hidden lg:flex lg:w-64 lg:flex-col lg:fixed lg:inset-y-0 bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800 p-5 justify-between">
          <div>
            <div onClick={() => navigate('landing')} className="flex items-center gap-2.5 cursor-pointer mb-8">
              <div className="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white flex items-center justify-center shadow">
                <Sparkles className="w-5 h-5" />
              </div>
              <span className="text-lg font-black bg-gradient-to-r from-indigo-600 to-violet-600 bg-clip-text text-transparent">
                Skill Swap
              </span>
            </div>

            <nav className="space-y-1">
              {navItems.map((item) => {
                const Icon = item.icon;
                const active = page === item.id;
                return (
                  <button
                    key={item.id}
                    onClick={() => navigate(item.id)}
                    className={`w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-sm font-semibold transition ${
                      active
                        ? 'bg-indigo-600 text-white shadow-md'
                        : 'text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800'
                    }`}
                  >
                    <span className="flex items-center gap-2.5">
                      <Icon className="w-4 h-4" /> {item.label}
                    </span>
                    {item.id === 'notifications' && unreadNotifCount > 0 && (
                      <span className="px-2 py-0.5 rounded-full bg-rose-500 text-white text-[10px] font-bold">
                        {unreadNotifCount}
                      </span>
                    )}
                  </button>
                );
              })}
            </nav>
          </div>

          <div className="pt-4 border-t border-slate-200 dark:border-slate-800 space-y-2">
            <div className="flex items-center gap-2.5 px-2">
              <Avatar profile={currentUser} size="sm" />
              <div className="overflow-hidden">
                <div className="text-xs font-bold truncate">{currentUser.fullName}</div>
                <div className="text-[10px] text-slate-400 capitalize">{currentUser.role}</div>
              </div>
            </div>
            <div className="flex gap-2">
              <button
                onClick={() => setDarkMode(!darkMode)}
                className="flex-1 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold flex items-center justify-center gap-1"
              >
                {darkMode ? <Sun className="w-3.5 h-3.5" /> : <Moon className="w-3.5 h-3.5" />}
                {darkMode ? 'Light' : 'Dark'}
              </button>
              <button
                onClick={handleLogout}
                className="flex-1 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-600 text-xs font-bold flex items-center justify-center gap-1"
              >
                <LogOut className="w-3.5 h-3.5" /> Logout
              </button>
            </div>
          </div>
        </aside>

        {/* Mobile Top Bar */}
        <div className="lg:hidden sticky top-0 z-30 bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 px-4 h-14 flex items-center justify-between">
          <div onClick={() => navigate('landing')} className="flex items-center gap-2 font-black text-indigo-600">
            <Sparkles className="w-5 h-5" /> Skill Swap
          </div>
          <div className="flex items-center gap-2">
            <button onClick={() => setDarkMode(!darkMode)} className="p-2 rounded-lg">
              {darkMode ? <Sun className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
            </button>
            <button onClick={() => setMobileMenuOpen(!mobileMenuOpen)} className="p-2 rounded-lg">
              {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
            </button>
          </div>
        </div>

        {/* Mobile Drawer */}
        {mobileMenuOpen && (
          <div className="lg:hidden bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 p-4 space-y-1">
            {navItems.map((item) => (
              <button
                key={item.id}
                onClick={() => navigate(item.id)}
                className="w-full text-left px-3 py-2 rounded-xl text-sm font-semibold hover:bg-slate-100 dark:hover:bg-slate-800"
              >
                {item.label}
              </button>
            ))}
            <button onClick={handleLogout} className="w-full text-left px-3 py-2 rounded-xl text-sm font-bold text-rose-600">
              Logout
            </button>
          </div>
        )}

        {/* Main Content */}
        <main className="flex-1 lg:pl-64 p-4 sm:p-8 max-w-7xl w-full mx-auto">
          {activeContent}
        </main>
      </div>
    );
  };

  return (
    <div className={darkMode ? 'dark' : ''}>
      {/* Global Toast Banner */}
      {toast && (
        <div className="fixed bottom-5 right-5 z-50 max-w-sm px-4 py-3 rounded-2xl shadow-2xl border bg-slate-900 text-white border-slate-700 text-xs font-semibold flex items-center gap-2.5">
          {toast.type === 'error' ? (
            <AlertTriangle className="w-4 h-4 text-rose-400 shrink-0" />
          ) : (
            <CheckCircle2 className="w-4 h-4 text-emerald-400 shrink-0" />
          )}
          <span>{toast.message}</span>
        </div>
      )}

      {!currentUser ? (
        page === 'login' ? (
          renderLoginPage()
        ) : page === 'register' ? (
          renderRegisterPage()
        ) : (
          renderLandingPage()
        )
      ) : (
        renderAuthenticatedShell()
      )}

      {/* Modals */}
      <BookSessionModal />
      <CheckoutModal />
      <ReviewModal />
      <ReportModal />
    </div>
  );
}
