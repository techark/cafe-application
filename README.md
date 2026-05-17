================================================================================
FILE: src/styles.css
================================================================================
@import "tailwindcss" source(none);
@source "../src";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-cream: var(--cream);
  --color-espresso: var(--espresso);
  --color-gold: var(--gold);
  --font-display: "Cormorant Garamond", ui-serif, Georgia, serif;
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}

@layer base {
  @import url("https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap");
}

:root {
  --radius: 0.5rem;
  --background: oklch(0.97 0.012 80);
  --foreground: oklch(0.22 0.03 40);
  --card: oklch(0.99 0.008 80);
  --card-foreground: oklch(0.22 0.03 40);
  --popover: oklch(0.99 0.008 80);
  --popover-foreground: oklch(0.22 0.03 40);
  --primary: oklch(0.28 0.04 40);
  --primary-foreground: oklch(0.97 0.012 80);
  --secondary: oklch(0.92 0.02 75);
  --secondary-foreground: oklch(0.28 0.04 40);
  --muted: oklch(0.93 0.015 75);
  --muted-foreground: oklch(0.48 0.03 50);
  --accent: oklch(0.7 0.13 55);
  --accent-foreground: oklch(0.99 0.008 80);
  --destructive: oklch(0.55 0.2 25);
  --destructive-foreground: oklch(0.99 0.008 80);
  --border: oklch(0.85 0.02 70);
  --input: oklch(0.88 0.02 70);
  --ring: oklch(0.7 0.13 55);
  --cream: oklch(0.95 0.025 85);
  --espresso: oklch(0.22 0.03 40);
  --gold: oklch(0.74 0.13 70);
}

.dark {
  --background: oklch(0.18 0.02 40);
  --foreground: oklch(0.95 0.015 80);
  --card: oklch(0.22 0.025 40);
  --card-foreground: oklch(0.95 0.015 80);
  --popover: oklch(0.22 0.025 40);
  --popover-foreground: oklch(0.95 0.015 80);
  --primary: oklch(0.95 0.015 80);
  --primary-foreground: oklch(0.22 0.03 40);
  --secondary: oklch(0.28 0.03 40);
  --secondary-foreground: oklch(0.95 0.015 80);
  --muted: oklch(0.28 0.03 40);
  --muted-foreground: oklch(0.7 0.03 70);
  --accent: oklch(0.74 0.13 70);
  --accent-foreground: oklch(0.22 0.03 40);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 12%);
  --ring: oklch(0.74 0.13 70);
}

@layer base {
  * {
    border-color: var(--color-border);
  }
  body {
    background-color: var(--color-background);
    color: var(--color-foreground);
    font-family: var(--font-sans);
    font-feature-settings: "ss01", "cv11";
  }
  h1, h2, h3, .font-display {
    font-family: var(--font-display);
    letter-spacing: -0.01em;
  }
}


================================================================================
FILE: src/lib/cafe-data.ts
================================================================================
export type MenuItem = {
  id: string;
  name: string;
  description: string;
  price: number;
  category: "Espresso" | "Brews" | "Pastry" | "Brunch";
  tag?: string;
};

export const MENU: MenuItem[] = [
  { id: "esp", name: "Espresso", description: "Single origin Ethiopian, double shot", price: 3.5, category: "Espresso", tag: "Signature" },
  { id: "mac", name: "Macchiato", description: "Espresso marked with steamed milk foam", price: 4.0, category: "Espresso" },
  { id: "cap", name: "Cappuccino", description: "Equal parts espresso, milk, foam", price: 4.5, category: "Espresso" },
  { id: "lat", name: "Vanilla Latte", description: "Silky steamed milk, Madagascar vanilla", price: 5.25, category: "Espresso" },
  { id: "moc", name: "Mocha", description: "Dark Belgian chocolate, espresso, milk", price: 5.5, category: "Espresso" },
  { id: "flw", name: "Flat White", description: "Velvety microfoam, ristretto base", price: 4.75, category: "Espresso", tag: "Popular" },

  { id: "cb", name: "Cold Brew", description: "16-hour steeped, smooth & low acid", price: 4.5, category: "Brews" },
  { id: "nit", name: "Nitro Coffee", description: "Cascading nitrogen, creamy head", price: 5.5, category: "Brews", tag: "New" },
  { id: "pou", name: "Pour Over", description: "Hand-poured Chemex, single origin", price: 5.0, category: "Brews" },
  { id: "mat", name: "Iced Matcha", description: "Ceremonial grade, oat milk", price: 5.75, category: "Brews" },

  { id: "cro", name: "Butter Croissant", description: "Flaky, 3-day laminated French butter", price: 4.25, category: "Pastry" },
  { id: "pac", name: "Pain au Chocolat", description: "Twin batons of 70% dark chocolate", price: 4.75, category: "Pastry" },
  { id: "can", name: "Cardamom Bun", description: "Swedish style, hand-knotted", price: 5.0, category: "Pastry", tag: "House" },
  { id: "sco", name: "Almond Scone", description: "Toasted almonds, demerara crust", price: 3.75, category: "Pastry" },

  { id: "avo", name: "Avocado Toast", description: "Sourdough, chili crisp, soft egg", price: 12.0, category: "Brunch" },
  { id: "gra", name: "House Granola", description: "Greek yogurt, seasonal compote", price: 9.5, category: "Brunch" },
  { id: "qui", name: "Spinach Quiche", description: "All-butter crust, gruyère", price: 11.0, category: "Brunch" },
  { id: "san", name: "Egg & Cheese", description: "Brioche, aged cheddar, aioli", price: 10.5, category: "Brunch" },
];

export const CATEGORIES: MenuItem["category"][] = ["Espresso", "Brews", "Pastry", "Brunch"];


================================================================================
FILE: src/hooks/use-cart.ts
================================================================================
import { create } from "zustand";
import type { MenuItem } from "@/lib/cafe-data";

export type CartLine = MenuItem & { qty: number };

type CartState = {
  lines: CartLine[];
  add: (item: MenuItem) => void;
  remove: (id: string) => void;
  setQty: (id: string, qty: number) => void;
  clear: () => void;
};

export const useCart = create<CartState>((set) => ({
  lines: [],
  add: (item) =>
    set((s) => {
      const existing = s.lines.find((l) => l.id === item.id);
      if (existing) {
        return { lines: s.lines.map((l) => (l.id === item.id ? { ...l, qty: l.qty + 1 } : l)) };
      }
      return { lines: [...s.lines, { ...item, qty: 1 }] };
    }),
  remove: (id) => set((s) => ({ lines: s.lines.filter((l) => l.id !== id) })),
  setQty: (id, qty) =>
    set((s) => ({
      lines: qty <= 0 ? s.lines.filter((l) => l.id !== id) : s.lines.map((l) => (l.id === id ? { ...l, qty } : l)),
    })),
  clear: () => set({ lines: [] }),
}));

export const cartTotals = (lines: CartLine[]) => {
  const subtotal = lines.reduce((a, l) => a + l.price * l.qty, 0);
  const tax = subtotal * 0.0875;
  const tip = subtotal * 0.1;
  const total = subtotal + tax + tip;
  const count = lines.reduce((a, l) => a + l.qty, 0);
  return { subtotal, tax, tip, total, count };
};


================================================================================
FILE: src/components/cafe/cart.tsx
================================================================================
import { useMemo, useState } from "react";
import { Sheet, SheetContent, SheetHeader, SheetTitle, SheetTrigger } from "@/components/ui/sheet";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Separator } from "@/components/ui/separator";
import { Badge } from "@/components/ui/badge";
import { ShoppingBag, Minus, Plus, Trash2, Coffee, CreditCard, CheckCircle2, Lock } from "lucide-react";
import { useCart, cartTotals } from "@/hooks/use-cart";
import type { MenuItem } from "@/lib/cafe-data";
import { toast } from "sonner";

const fmt = (n: number) => `$${n.toFixed(2)}`;

export function CartSheet({ children }: { children: React.ReactNode }) {
  const { lines, setQty, remove, clear } = useCart();
  const { subtotal, tax, tip, total, count } = useMemo(() => cartTotals(lines), [lines]);
  const [open, setOpen] = useState(false);
  const [checkoutOpen, setCheckoutOpen] = useState(false);

  return (
    <>
      <Sheet open={open} onOpenChange={setOpen}>
        <SheetTrigger asChild>{children}</SheetTrigger>
        <SheetContent className="flex flex-col gap-0 p-0 w-full sm:max-w-md">
          <SheetHeader className="px-6 pt-6 pb-4 border-b">
            <SheetTitle className="font-display text-3xl">Your Order</SheetTitle>
            <p className="text-sm text-muted-foreground">{count} {count === 1 ? "item" : "items"}</p>
          </SheetHeader>

          <div className="flex-1 overflow-y-auto px-6 py-4">
            {lines.length === 0 ? (
              <div className="flex flex-col items-center justify-center h-full text-center gap-3 py-20">
                <div className="h-16 w-16 rounded-full bg-muted flex items-center justify-center">
                  <Coffee className="h-7 w-7 text-muted-foreground" />
                </div>
                <p className="text-muted-foreground">Your cup is empty.</p>
              </div>
            ) : (
              <ul className="divide-y">
                {lines.map((l) => (
                  <li key={l.id} className="py-4 flex gap-3">
                    <div className="flex-1 min-w-0">
                      <p className="font-display text-lg leading-tight">{l.name}</p>
                      <p className="text-xs text-muted-foreground mt-0.5">{fmt(l.price)} each</p>
                      <div className="flex items-center gap-2 mt-3">
                        <Button size="icon" variant="outline" className="h-7 w-7 rounded-full" onClick={() => setQty(l.id, l.qty - 1)}>
                          <Minus className="h-3 w-3" />
                        </Button>
                        <span className="w-6 text-center text-sm font-medium tabular-nums">{l.qty}</span>
                        <Button size="icon" variant="outline" className="h-7 w-7 rounded-full" onClick={() => setQty(l.id, l.qty + 1)}>
                          <Plus className="h-3 w-3" />
                        </Button>
                        <button onClick={() => remove(l.id)} className="ml-2 text-muted-foreground hover:text-destructive transition-colors">
                          <Trash2 className="h-4 w-4" />
                        </button>
                      </div>
                    </div>
                    <div className="text-right font-medium tabular-nums">{fmt(l.price * l.qty)}</div>
                  </li>
                ))}
              </ul>
            )}
          </div>

          {lines.length > 0 && (
            <div className="border-t bg-secondary/40 px-6 py-5 space-y-3">
              <div className="space-y-1.5 text-sm">
                <Row label="Subtotal" value={fmt(subtotal)} />
                <Row label="Tax (8.75%)" value={fmt(tax)} />
                <Row label="Tip (10%)" value={fmt(tip)} muted />
              </div>
              <Separator />
              <div className="flex items-center justify-between">
                <span className="font-display text-xl">Total</span>
                <span className="font-display text-2xl tabular-nums">{fmt(total)}</span>
              </div>
              <Button
                className="w-full h-12 text-base"
                onClick={() => { setOpen(false); setCheckoutOpen(true); }}
              >
                <CreditCard className="h-4 w-4" /> Proceed to Checkout
              </Button>
            </div>
          )}
        </SheetContent>
      </Sheet>

      <CheckoutDialog
        open={checkoutOpen}
        onOpenChange={setCheckoutOpen}
        onSuccess={() => { clear(); toast.success("Order placed — see you soon."); }}
      />
    </>
  );
}

function Row({ label, value, muted }: { label: string; value: string; muted?: boolean }) {
  return (
    <div className={`flex justify-between ${muted ? "text-muted-foreground" : ""}`}>
      <span>{label}</span>
      <span className="tabular-nums">{value}</span>
    </div>
  );
}

function CheckoutDialog({ open, onOpenChange, onSuccess }: { open: boolean; onOpenChange: (v: boolean) => void; onSuccess: () => void }) {
  const { lines } = useCart();
  const totals = useMemo(() => cartTotals(lines), [lines]);
  const [step, setStep] = useState<"pay" | "done">("pay");
  const [processing, setProcessing] = useState(false);
  const [card, setCard] = useState("");
  const [exp, setExp] = useState("");
  const [cvc, setCvc] = useState("");
  const [name, setName] = useState("");
  const [orderId] = useState(() => Math.random().toString(36).slice(2, 8).toUpperCase());

  const formatCard = (v: string) => v.replace(/\D/g, "").slice(0, 16).replace(/(.{4})/g, "$1 ").trim();
  const formatExp = (v: string) => {
    const d = v.replace(/\D/g, "").slice(0, 4);
    return d.length >= 3 ? `${d.slice(0, 2)}/${d.slice(2)}` : d;
  };

  const valid = card.replace(/\s/g, "").length >= 15 && exp.length >= 4 && cvc.length >= 3 && name.length > 1;

  const submit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!valid) return;
    setProcessing(true);
    await new Promise((r) => setTimeout(r, 1400));
    setProcessing(false);
    setStep("done");
  };

  const close = (v: boolean) => {
    onOpenChange(v);
    if (!v && step === "done") {
      onSuccess();
      setTimeout(() => setStep("pay"), 200);
    }
  };

  return (
    <Dialog open={open} onOpenChange={close}>
      <DialogContent className="sm:max-w-2xl p-0 overflow-hidden">
        {step === "pay" ? (
          <div className="grid md:grid-cols-[1fr_1.1fr]">
            <div className="bg-primary text-primary-foreground p-6 md:p-8">
              <DialogHeader>
                <DialogTitle className="font-display text-2xl text-primary-foreground">Order Summary</DialogTitle>
              </DialogHeader>
              <ul className="mt-6 space-y-3 text-sm max-h-64 overflow-y-auto pr-2">
                {lines.map((l) => (
                  <li key={l.id} className="flex justify-between gap-3">
                    <span className="opacity-90">{l.qty} × {l.name}</span>
                    <span className="tabular-nums">{fmt(l.price * l.qty)}</span>
                  </li>
                ))}
              </ul>
              <div className="border-t border-primary-foreground/15 mt-6 pt-4 space-y-1.5 text-sm">
                <Row label="Subtotal" value={fmt(totals.subtotal)} />
                <Row label="Tax" value={fmt(totals.tax)} />
                <Row label="Tip" value={fmt(totals.tip)} />
              </div>
              <div className="border-t border-primary-foreground/15 mt-3 pt-3 flex justify-between items-baseline">
                <span className="font-display text-lg">Total</span>
                <span className="font-display text-3xl tabular-nums">{fmt(totals.total)}</span>
              </div>
            </div>

            <form onSubmit={submit} className="p-6 md:p-8 space-y-4">
              <div>
                <h3 className="font-display text-2xl">Payment</h3>
                <p className="text-xs text-muted-foreground flex items-center gap-1.5 mt-1">
                  <Lock className="h-3 w-3" /> Secured by Brew Pay
                </p>
              </div>

              <div className="space-y-2">
                <Label htmlFor="name">Name on card</Label>
                <Input id="name" placeholder="Jane Doe" value={name} onChange={(e) => setName(e.target.value)} required />
              </div>

              <div className="space-y-2">
                <Label htmlFor="card">Card number</Label>
                <Input
                  id="card" inputMode="numeric" placeholder="4242 4242 4242 4242"
                  value={card} onChange={(e) => setCard(formatCard(e.target.value))} required
                />
              </div>

              <div className="grid grid-cols-2 gap-3">
                <div className="space-y-2">
                  <Label htmlFor="exp">Expiry</Label>
                  <Input id="exp" placeholder="MM/YY" value={exp} onChange={(e) => setExp(formatExp(e.target.value))} required />
                </div>
                <div className="space-y-2">
                  <Label htmlFor="cvc">CVC</Label>
                  <Input id="cvc" inputMode="numeric" maxLength={4} placeholder="123"
                    value={cvc} onChange={(e) => setCvc(e.target.value.replace(/\D/g, ""))} required />
                </div>
              </div>

              <Button type="submit" className="w-full h-12 text-base mt-2" disabled={!valid || processing}>
                {processing ? "Processing…" : `Pay ${fmt(totals.total)}`}
              </Button>
            </form>
          </div>
        ) : (
          <div className="p-8 md:p-12 text-center">
            <div className="mx-auto h-16 w-16 rounded-full bg-accent/15 flex items-center justify-center">
              <CheckCircle2 className="h-8 w-8 text-accent" />
            </div>
            <h3 className="font-display text-3xl mt-5">Order Confirmed</h3>
            <p className="text-muted-foreground mt-1">Order #{orderId} · ready in ~8 min</p>

            <div className="mt-8 text-left bg-secondary/50 rounded-lg p-5 border border-dashed">
              <div className="flex justify-between items-baseline">
                <span className="font-display text-lg">Receipt</span>
                <span className="text-xs text-muted-foreground">{new Date().toLocaleString()}</span>
              </div>
              <ul className="mt-3 space-y-1.5 text-sm">
                {lines.map((l) => (
                  <li key={l.id} className="flex justify-between">
                    <span>{l.qty} × {l.name}</span>
                    <span className="tabular-nums">{fmt(l.price * l.qty)}</span>
                  </li>
                ))}
              </ul>
              <Separator className="my-3" />
              <div className="space-y-1 text-sm">
                <Row label="Subtotal" value={fmt(totals.subtotal)} muted />
                <Row label="Tax" value={fmt(totals.tax)} muted />
                <Row label="Tip" value={fmt(totals.tip)} muted />
                <div className="flex justify-between font-medium pt-1">
                  <span>Paid</span><span className="tabular-nums">{fmt(totals.total)}</span>
                </div>
              </div>
            </div>

            <Button className="mt-6 w-full h-12" onClick={() => close(false)}>Done</Button>
          </div>
        )}
      </DialogContent>
    </Dialog>
  );
}

export function CartButton() {
  const count = useCart((s) => s.lines.reduce((a, l) => a + l.qty, 0));
  return (
    <CartSheet>
      <Button variant="outline" className="relative gap-2 rounded-full pl-3 pr-4 h-10 border-foreground/15">
        <ShoppingBag className="h-4 w-4" />
        <span className="text-sm">Cart</span>
        {count > 0 && (
          <Badge className="absolute -top-1.5 -right-1.5 h-5 min-w-5 px-1 rounded-full bg-accent text-accent-foreground border-0 tabular-nums">
            {count}
          </Badge>
        )}
      </Button>
    </CartSheet>
  );
}

export function AddButton({ item }: { item: MenuItem }) {
  const add = useCart((s) => s.add);
  return (
    <Button
      size="sm" variant="ghost"
      className="rounded-full h-9 w-9 p-0 bg-foreground text-background hover:bg-accent hover:text-accent-foreground transition-all"
      onClick={() => { add(item); toast(`${item.name} added`, { description: fmt(item.price) }); }}
      aria-label={`Add ${item.name}`}
    >
      <Plus className="h-4 w-4" />
    </Button>
  );
}


================================================================================
FILE: src/routes/index.tsx
================================================================================
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { Toaster } from "@/components/ui/sonner";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { MENU, CATEGORIES, type MenuItem } from "@/lib/cafe-data";
import { CartButton, AddButton, CartSheet } from "@/components/cafe/cart";
import { Coffee, Clock, MapPin, Leaf, Award, ChevronRight } from "lucide-react";
import heroImg from "@/assets/hero.jpg";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Maison Brew — Specialty Cafe & Order" },
      { name: "description", content: "Order specialty espresso, pour-overs, pastries and brunch from Maison Brew. Fast in-app checkout." },
    ],
  }),
  component: Index,
});

function Index() {
  const [cat, setCat] = useState<MenuItem["category"]>("Espresso");
  const items = MENU.filter((m) => m.category === cat);

  return (
    <div className="min-h-screen bg-background text-foreground">
      <Toaster position="top-center" richColors />

      {/* Nav */}
      <header className="sticky top-0 z-40 backdrop-blur-xl bg-background/75 border-b border-border/60">
        <div className="max-w-7xl mx-auto px-5 md:px-8 h-16 flex items-center justify-between">
          <a href="#" className="flex items-center gap-2">
            <div className="h-8 w-8 rounded-full bg-primary text-primary-foreground grid place-items-center">
              <Coffee className="h-4 w-4" />
            </div>
            <span className="font-display text-xl">Maison Brew</span>
          </a>
          <nav className="hidden md:flex items-center gap-8 text-sm text-muted-foreground">
            <a href="#menu" className="hover:text-foreground transition">Menu</a>
            <a href="#story" className="hover:text-foreground transition">Our Story</a>
            <a href="#visit" className="hover:text-foreground transition">Visit</a>
          </nav>
          <CartButton />
        </div>
      </header>

      {/* Hero */}
      <section className="relative overflow-hidden">
        <div className="max-w-7xl mx-auto px-5 md:px-8 pt-12 md:pt-20 pb-16 md:pb-24 grid md:grid-cols-2 gap-10 md:gap-16 items-center">
          <div>
            <Badge variant="outline" className="rounded-full border-foreground/20 text-xs px-3 py-1 mb-6">
              <span className="h-1.5 w-1.5 rounded-full bg-accent mr-2" /> Open today · 7am – 8pm
            </Badge>
            <h1 className="font-display text-5xl md:text-7xl leading-[0.95]">
              A quiet ritual,<br />
              <span className="italic text-accent">poured slowly.</span>
            </h1>
            <p className="mt-6 text-lg text-muted-foreground max-w-md leading-relaxed">
              Single-origin espresso, hand-laminated pastry, and unhurried mornings.
              Order ahead and skip the line.
            </p>
            <div className="mt-8 flex flex-wrap gap-3">
              <CartSheet>
                <Button size="lg" className="h-12 px-7 text-base rounded-full">
                  Start an Order <ChevronRight className="h-4 w-4" />
                </Button>
              </CartSheet>
              <Button variant="outline" size="lg" className="h-12 px-7 text-base rounded-full border-foreground/20" asChild>
                <a href="#menu">View Menu</a>
              </Button>
            </div>

            <div className="mt-12 grid grid-cols-3 gap-6 max-w-md">
              <Stat icon={Award} label="Specialty grade" />
              <Stat icon={Leaf} label="Direct trade" />
              <Stat icon={Clock} label="Ready in 8 min" />
            </div>
          </div>

          <div className="relative">
            <div className="absolute -inset-6 bg-gradient-to-br from-accent/20 to-transparent blur-3xl -z-10" />
            <img
              src={heroImg} alt="Latte with rosetta art"
              width={1600} height={1024}
              className="w-full aspect-[4/5] object-cover rounded-2xl shadow-2xl"
            />
            <div className="absolute -bottom-6 -left-6 bg-card border rounded-xl p-4 shadow-xl max-w-[200px]">
              <p className="font-display text-3xl leading-none">4.9</p>
              <p className="text-xs text-muted-foreground mt-1">★★★★★ from 2,438 guests</p>
            </div>
          </div>
        </div>
      </section>

      {/* Menu */}
      <section id="menu" className="border-t border-border/60 bg-secondary/30">
        <div className="max-w-7xl mx-auto px-5 md:px-8 py-16 md:py-24">
          <div className="flex flex-wrap items-end justify-between gap-6 mb-10">
            <div>
              <p className="text-sm uppercase tracking-widest text-muted-foreground">The Menu</p>
              <h2 className="font-display text-4xl md:text-5xl mt-2">Crafted to order</h2>
            </div>
            <div className="flex flex-wrap gap-2">
              {CATEGORIES.map((c) => (
                <button
                  key={c}
                  onClick={() => setCat(c)}
                  className={`px-4 h-10 rounded-full text-sm transition-all border ${
                    cat === c
                      ? "bg-primary text-primary-foreground border-primary"
                      : "bg-card border-border hover:border-foreground/40"
                  }`}
                >
                  {c}
                </button>
              ))}
            </div>
          </div>

          <ul className="grid sm:grid-cols-2 lg:grid-cols-3 gap-x-8 gap-y-2">
            {items.map((item) => (
              <li key={item.id} className="group border-b border-border/60 py-5 flex items-start gap-4">
                <div className="flex-1 min-w-0">
                  <div className="flex items-baseline gap-2 flex-wrap">
                    <h3 className="font-display text-xl leading-tight">{item.name}</h3>
                    {item.tag && (
                      <span className="text-[10px] uppercase tracking-wider text-accent">· {item.tag}</span>
                    )}
                  </div>
                  <p className="text-sm text-muted-foreground mt-1 leading-snug">{item.description}</p>
                  <p className="mt-2 font-medium tabular-nums">${item.price.toFixed(2)}</p>
                </div>
                <AddButton item={item} />
              </li>
            ))}
          </ul>
        </div>
      </section>

      {/* Story */}
      <section id="story" className="border-t border-border/60">
        <div className="max-w-5xl mx-auto px-5 md:px-8 py-20 md:py-28 text-center">
          <p className="text-sm uppercase tracking-widest text-muted-foreground">Est. 2014</p>
          <h2 className="font-display text-4xl md:text-6xl mt-3 leading-tight">
            We source beans the way <span className="italic text-accent">vintners source grapes</span>—
            small lots, named farms, one season at a time.
          </h2>
          <p className="mt-8 text-muted-foreground max-w-2xl mx-auto leading-relaxed">
            Every cup is pulled by a trained barista, every pastry baked in-house at dawn.
            We believe a cafe should feel like a held breath in the middle of a noisy day.
          </p>
        </div>
      </section>

      {/* Visit */}
      <section id="visit" className="border-t border-border/60 bg-primary text-primary-foreground">
        <div className="max-w-7xl mx-auto px-5 md:px-8 py-16 md:py-20 grid md:grid-cols-3 gap-10">
          <div>
            <p className="text-xs uppercase tracking-widest opacity-60">Find Us</p>
            <h3 className="font-display text-3xl mt-2 flex items-center gap-2">
              <MapPin className="h-5 w-5" /> Visit the Shop
            </h3>
            <p className="mt-3 opacity-80">214 Linden Ave<br />Brooklyn, NY 11216</p>
          </div>
          <div>
            <p className="text-xs uppercase tracking-widest opacity-60">Hours</p>
            <ul className="mt-4 space-y-1.5 text-sm opacity-90">
              <li className="flex justify-between"><span>Mon – Fri</span><span>7:00 – 20:00</span></li>
              <li className="flex justify-between"><span>Saturday</span><span>8:00 – 21:00</span></li>
              <li className="flex justify-between"><span>Sunday</span><span>8:00 – 18:00</span></li>
            </ul>
          </div>
          <div>
            <p className="text-xs uppercase tracking-widest opacity-60">Stay close</p>
            <p className="mt-4 opacity-90 text-sm leading-relaxed">
              New beans, seasonal pastries, and the occasional cupping invitation — once a month, never more.
            </p>
            <form className="mt-4 flex gap-2">
              <input type="email" placeholder="you@email.com"
                className="flex-1 h-10 px-4 rounded-full bg-primary-foreground/10 border border-primary-foreground/20 text-sm placeholder:text-primary-foreground/50 outline-none focus:border-accent" />
              <Button type="button" variant="secondary" className="rounded-full h-10">Join</Button>
            </form>
          </div>
        </div>
        <div className="border-t border-primary-foreground/10">
          <div className="max-w-7xl mx-auto px-5 md:px-8 py-5 flex flex-wrap justify-between gap-2 text-xs opacity-60">
            <span>© {new Date().getFullYear()} Maison Brew Coffee Co.</span>
            <span>Brewed with care in Brooklyn.</span>
          </div>
        </div>
      </section>
    </div>
  );
}

function Stat({ icon: Icon, label }: { icon: React.ComponentType<{ className?: string }>; label: string }) {
  return (
    <div className="flex flex-col gap-1.5">
      <Icon className="h-4 w-4 text-accent" />
      <span className="text-xs text-muted-foreground leading-tight">{label}</span>
    </div>
  );
}

