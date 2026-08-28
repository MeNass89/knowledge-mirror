# Premium App Bible — Code with Beto

**Source:** "Why AI-Built Apps Feel Cheap (And How to Fix It)" — Code with Beto (Alberto Moedano)
**Video:** https://www.youtube.com/watch?v=yH0QwDpV4ZM
**Blog:** https://codewithbeto.dev/blog/how-i-make-apps-feel-premium
**Companion blogs:** glow-input-reanimated-css, haptic-feedback-expo-router-native-tabs, expo-ui-tips
**Ingested:** 2026-05-28
**Priority:** ESSENTIAL — core reference for Vision Trainer premium overhaul and any future app

---

## The $20/month Philosophy

> "The differences between a premium application and a low-quality, maybe bad coded application are in the details. It's not about implementation — you could actually generate it with AI — but if you don't know about these little details that level up your application, you're never going to be able to create a premium application."

Beto's AI Tattoo app (Inkigo) charges **$20/month** or **$10/week** in a niche where every competitor charges $3.99. None of his competitors match the quality. People pay 5× because the app *feels* premium, *feels* real, *feels* high-quality, and *actually works*. This is the gap between a $3.99 slop app and a $20/month premium subscription.

> "These subtle details are acquired throughout years of experience of building mobile applications or exposing yourself to high-quality designs and premium applications out there."

The shortcut: study this document and implement every single detail.

---

## The Compound Effect — THE Core Insight

> "Something important to notice is that none of this alone makes your application feel premium. Premium is what happens when you stack 20 of these little subtle details and decisions on top of each other. Users won't notice, maybe, every single detail, but they will know that this app feels different. And that's the goal."

This is not a list of 5 things to cherry-pick. It's a minimum of 20+ micro-details that COMPOUND. Skip half and you're back to $3.99 slop territory. Each detail alone is invisible. Together they create an instinct-level "this app is legit" feeling that users can't articulate but absolutely feel — and pay for.

---

## Detail 1: Press States & Spring Physics

### What It Is
The 100 milliseconds between finger touching screen and action firing. In a premium app: tiny scale-down, the button feels like a physical object responding to you. In a cheap app: nothing happens until the action fires. Flat rectangle responding to nothing.

### The Exact Behavior
1. User presses → element scales down slightly (~0.95-0.97)
2. Very quick animation, spring physics (not linear easing)
3. User can **cancel by scrolling** — element scales back to normal
4. If user releases (without scroll), action fires
5. This communicates TWO things:
   - **Press detected:** "We see your intent, we're ready"
   - **Cancel detected:** "We know you changed your mind, no action will fire"

### Why It Matters
> "It communicates to the user that they are actually performing an action and the application detected their intent of pressing this card. If they release, that means they are going to navigate. And if you scroll, the item cancels the gesture — that communicates to the user that they are NOT going to navigate if they release at this point because they canceled the press event."

Every single interactive element needs this. Buttons, cards, list items, tabs, images — anything you can tap.

### Implementation — React Native
**Package: `pressto`**
- Built on `react-native-reanimated` + `react-native-gesture-handler`
- Drop-in replacement: swap `Pressable` → `PressableOpacity` from pressto
- That's literally it. One import change per component.

```jsx
// BEFORE (cheap)
import { Pressable } from 'react-native';
<Pressable onPress={handlePress}>...</Pressable>

// AFTER (premium)
import { PressableOpacity } from 'pressto';
<PressableOpacity onPress={handlePress}>...</PressableOpacity>
```

**iOS 26 bonus:** Liquid Glass handles this beautifully out of the box — buttons react and detect finger movement. But you still need pressto for:
1. Android users
2. Anyone not on iOS 26 yet

### Implementation — Web PWA (Vision Trainer NOW)
**Framer Motion:**
```jsx
import { motion } from 'framer-motion';

<motion.button
  whileTap={{ scale: 0.96 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
  onClick={handleClick}
>
  Start Session
</motion.button>
```

Key: use `type: "spring"` not `type: "tween"`. Springs feel physical. Tweens feel digital.

For cancel-by-scroll behavior on web: use `whileTap` (automatically cancels if pointer leaves element).

---

## Detail 2: Subtle Animations — The Restraint Principle

### The Golden Rule
> "Most React Native developers and any mobile developer, once they learn how to animate things, they actually are going to overdo it. At that point, the application could actually start feeling cheap if you add too much animation. Too much of everything is going to make your application feel bad."

**Animate when something HAPPENS, not when you want to show off.** The moment your animation draws attention to itself, you've failed. The effect should be invisible — the user just feels "this is smooth."

> "The effect is not screaming, right? This is what you want. Elegant, clean, and subtle."

### The Specific Patterns (each one is mandatory)

#### Pattern A: Fade-in on First Load
When a screen loads, content fades in instead of appearing instantly.
> "That's a fading animation, very subtle, and it makes it feel way better instead of just putting the items on screen when they appear."

```jsx
// React Native — React Easing (App and Flow team)
// or Reanimated CSS animations

// Web — Framer Motion
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>
  {content}
</motion.div>
```

#### Pattern B: Cross-fade on Toggles
When toggling between states (selected/unselected, on/off), elements cross-fade instead of instantly swapping.
> "It's actually pretty hard to notice, but we are cross-fading the checkmark icon and the circle. It's cross-fading when you toggle it and it just makes it look way better, higher quality."

The fact that it's HARD TO NOTICE is the point. It's not a feature — it's quality.

```jsx
// Web — Framer Motion AnimatePresence
<AnimatePresence mode="wait">
  {isSelected ? (
    <motion.div key="check" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} transition={{ duration: 0.15 }}>
      <CheckIcon />
    </motion.div>
  ) : (
    <motion.div key="circle" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} transition={{ duration: 0.15 }}>
      <CircleIcon />
    </motion.div>
  )}
</AnimatePresence>
```

#### Pattern C: Toast Notifications
Success/error toasts slide in, auto-dismiss with fade. Never just appear/disappear.
> "A subtle animation again showing the toast and boom, it's gone."

#### Pattern D: Image Fade-in
Every single image, everywhere in the app, fades in when it loads. NEVER just pops.
> "Not sure if you noticed, but the image as well faded in super nicely."
> "You will notice how we have a fading super quick when the image appears in the playground."

This is one of the cheapest high-impact details. On web:
```css
img {
  animation: fadeIn 0.3s ease-out;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

Or with intersection observer for scroll-triggered:
```jsx
<motion.img
  initial={{ opacity: 0 }}
  whileInView={{ opacity: 1 }}
  transition={{ duration: 0.4 }}
  viewport={{ once: true }}
/>
```

#### Pattern E: Press Opacity on Images
> "When I press the image, we have an opacity that you can see briefly on the image because I'm pressing it."

Images that are tappable get a subtle opacity reduction on press (~0.85). Combined with press state scale from Detail 1.

#### Pattern F: Native Transitions
> "You should also take advantage of native animation depending on the platform. On iOS 18 and above, Apple introduced zoom transitions. That's just an animation that feels very nice, feels native, feels high quality. It feels like this is not a website, this is a real application."

For React Native: use Expo Router native transitions — they're free, look native, and signal "this is a real app."
For Web PWA: use View Transitions API where supported, fall back to Framer Motion page transitions.

### Anti-Patterns to AVOID
- Bouncy card entrances
- Parallax headers
- Swirling tabs
- "Theme park" home screens
- Any animation that makes the user think "oh, that's animated"

### Package Reference
- **React Native:** `react-easing` (App and Flow team) for fade animations
- **React Native:** `react-native-reanimated` CSS animation support for keyframe-based
- **Web:** Framer Motion v12

---

## Detail 3: Haptics — Physical Trust

### Why Haptics Are Non-Negotiable
> "Haptics are the closest thing in software to making a user trust your application physically. Things like success patterns when something was submitted, or a subtle tick when a toggle flips."

> "This also makes the application level up because it feels like you went a step beyond, right? It's not just static. You know that you are doing something on the application because you are feeling it."

Haptics bridge the gap between digital and physical. Users don't consciously think "oh nice haptic" — they subconsciously feel "this app is real, this app is solid."

### The Exact Haptic Patterns

| Trigger | Haptic Type | Intensity |
|---------|-------------|-----------|
| Tab switch | Impact Light | Subtle tick |
| Toggle flip | Impact Light | Subtle tick |
| Button press | Impact Medium | Firm tap |
| Form submission success | Success notification | Distinct pattern |
| Generation complete | Success notification | Reward feeling |
| Before/after slider drag | Continuous light impacts | Texture feedback |
| Error / failed action | Error notification | Warning pattern |
| Pull-to-refresh | Impact Light | Acknowledgment |
| Delete action | Impact Heavy | Weight/consequence |

### Implementation — React Native

**Package: `pulsar` (Software Mansion)**
Replaced Expo Haptics. Better API, composable custom patterns, ready-made presets.

```jsx
import { haptic } from 'pulsar';

// Simple presets
haptic.impact('light');    // tab switch, toggle
haptic.impact('medium');   // button press
haptic.notification('success');  // form submitted
haptic.notification('error');    // action failed

// Custom composed pattern for slider drag
haptic.impact('light'); // on each step
```

**Legacy approach (still works but Pulsar is better):**
```jsx
import * as Haptics from 'expo-haptics';
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
```

**Haptics on tab bar (Expo Router NativeTabs):**
```jsx
<NativeTabs
  screenListeners={{
    tabPress: () => {
      Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
    },
  }}
>
  {/* tabs */}
</NativeTabs>
```

If on older expo-router without `screenListeners`, patch it:
```bash
bun patch expo-router
```
Add `const Haptics = __importStar(require("expo-haptics"));` to imports in `NativeBottomTabsNavigator.js`, then add to `onTabChange` callback:
```js
if (process.env.EXPO_OS === 'ios') {
  Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
}
```

### Implementation — Web PWA (Vision Trainer NOW)
Limited but still worth adding where supported:
```js
// Android Chrome supports navigator.vibrate()
function hapticLight() {
  if ('vibrate' in navigator) navigator.vibrate(10);
}
function hapticSuccess() {
  if ('vibrate' in navigator) navigator.vibrate([10, 50, 10]);
}
```
iOS Safari: no vibration API. This is where React Native has a real advantage for premium feel.

---

## Detail 4: Keyboard Behavior — The AI App Detector

### Why This Is THE Tell
> "Keyboard behavior is what really separates a good high-quality application versus one that was created by ChatGPT."

This is the single easiest way to spot an AI-generated app. If the keyboard opens and the input is hidden behind it, or the button doesn't move, or the input doesn't auto-focus — instant "this was vibe-coded" signal.

### The Exact Patterns

#### Pattern A: Auto-focus on Navigate
When user navigates to a screen with a text input, the input auto-focuses and the keyboard opens. No tap required.
> "The keyboard appears, and the button reacts to the keyboard, and the input gets focused. Everything looks super nice."

#### Pattern B: Button Reacts to Keyboard
The CTA button moves UP when the keyboard opens, always staying visible above the keyboard. Never hidden.

#### Pattern C: Dynamic Input Growth
As user types, the input field grows in height (up to N lines max, then internal scroll).
> "As I type, the input is going to grow. I'm using Expo UI in this part. I only have four lines. After that, it's going to have a little scroll view inside the input."

#### Pattern D: Gesture-based Keyboard Control
Swipe down to dismiss keyboard. Drag up to bring it back. Natural, physical.
> "When I swipe down, drag up and down, the keyboard gets blurred and focused automatically."

#### Pattern E: Subtle Glow on Input While Typing
> "Another subtle animation, you can see the gradient glow effect as I type. This is another little detail. It's very subtle. The effect is not screaming."

**Full glow implementation (Reanimated CSS animations):**
```jsx
import { useState } from "react";
import { StyleSheet, TextInput, View } from "react-native";
import Animated, { type CSSAnimationKeyframes } from "react-native-reanimated";

const GLOW_COLOR = "#6C63FF"; // Use your brand color

const glowIn: CSSAnimationKeyframes = {
  from: { boxShadow: `0 0 0 0 ${GLOW_COLOR}00` },
  to: { boxShadow: `0 0 32px 4px ${GLOW_COLOR}80` },
};

const glowOut: CSSAnimationKeyframes = {
  from: { boxShadow: `0 0 32px 4px ${GLOW_COLOR}59` },
  to: { boxShadow: `0 0 0 0 ${GLOW_COLOR}00` },
};

export function GlowInput() {
  const [text, setText] = useState("");
  const hasText = text.length > 0;

  return (
    <View style={styles.container}>
      <Animated.View
        style={[
          styles.glow,
          {
            animationName: hasText ? glowIn : glowOut,
            animationDuration: hasText ? "400ms" : "500ms",
            animationFillMode: "forwards",
            animationTimingFunction: "ease-out",
          },
        ]}
      >
        <TextInput
          autoFocus
          value={text}
          onChangeText={setText}
          placeholder="Type something..."
          placeholderTextColor="#999"
          cursorColor={GLOW_COLOR}
          style={styles.input}
        />
      </Animated.View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: "center", paddingHorizontal: 24 },
  glow: { borderRadius: 999 },
  input: {
    color: "#fff",
    fontSize: 18,
    fontWeight: "500",
    paddingHorizontal: 20,
    paddingVertical: 16,
    backgroundColor: "#1c1c1e",
    borderRadius: 999,
    borderWidth: 1,
    borderColor: "#333",
  },
});
```

Key technique: TWO separate keyframe animations (glowIn and glowOut), toggled by state. `animationFillMode: "forwards"` holds the final state. No `useSharedValue`, no `useAnimatedStyle` — pure declarative CSS animations via Reanimated.

**Web PWA equivalent:**
```css
.input-wrapper {
  transition: box-shadow 0.4s ease-out;
  border-radius: 999px;
}
.input-wrapper.has-text {
  box-shadow: 0 0 32px 4px rgba(196, 154, 108, 0.5); /* Baudelaire amber */
}
```

### Package
**`react-native-keyboard-controller`** — THE package. The only viable option that works identically on iOS + Android. Handles:
- Keyboard-aware sticky views
- Gesture-based dismiss/focus
- Proper keyboard height tracking
- No layout jumps

### Expo UI Gotcha
When using Expo UI's SwiftUI `Host` component alongside keyboard controller:
```jsx
<Host matchContents ignoreSafeArea="keyboard">
  {/* your SwiftUI content */}
</Host>
```
`ignoreSafeArea="keyboard"` stops the SwiftUI host from double-handling keyboard avoidance (which creates too much space between keyboard and input).

For floating buttons that shouldn't move at all when keyboard appears:
```jsx
<Host matchContents ignoreSafeArea="all">
  {/* floating action button */}
</Host>
```

---

## Detail 5: Loading & Empty States — Contextual Guidance

### Empty States Are Onboarding Moments

> "This, in my opinion, is very clean, elegant. It shows you an icon and it explains to the user, let's get started."

Never show a blank screen. Every empty state is a mini-tutorial:
- **Icon** — visual cue for what goes here
- **Explanation** — what this screen is for
- **Call-to-action** — exactly what to do next

Examples:
- "You haven't generated anything yet. Describe your idea or choose a suggestion below."
- "You don't have any items saved yet. To create an item, press this button."
- "No sessions completed yet. Start your first training session to see your progress here."

For Vision Trainer specifically:
- Progress tab empty: "Complete your first session to track your visual improvement over time."
- Science tab empty: "Your contrast sensitivity function will appear here after your first assessment."
- Session history empty: "Your training history will appear here. Each session strengthens your neural pathways."

### Permission Requests — The Two-Step Pattern

> "It's way cleaner and it feels more premium if you onboard the user to each feature."

**NEVER** show the OS permission prompt cold. Always show your own screen first:

**Step 1: Custom explanation screen**
- Icon/illustration of the feature
- Clear explanation of WHY you need this permission
- Benefit to the user (not to you)
- "Continue" button

**Step 2: OS permission prompt**
User has context. They know what they're agreeing to. Result: ~100% allow rate.

> "In this case, the user is going to, 100% of the time, allow it because they know what we want to do with the camera."

> "Don't just show an alert saying 'oh, we want to send you notifications.' First, you need to explain why. And you need to make it compelling. Otherwise, people are going to think that it's going to be just marketing and they're just going to say no."

For Vision Trainer (future):
- Camera permission: "We use your camera to track eye position during training, ensuring accurate results."
- Notification permission: "We'll remind you of your daily training sessions — consistency is the key to measurable improvement."

### Loading States — Shimmer, Not Spinners

> "Instead of showing a spinner, or just saying that we are loading, we show this nice shimmer. It's like a classic nowadays with all the AI. I found that using the shimmer text makes it somehow feel like we are not waiting too much."

Shimmer text is the modern standard. It:
1. Feels faster than spinners (subjective perception)
2. Tells the user WHAT is loading ("Generating your design..." not just spinning)
3. Looks premium and AI-native
4. Communicates progress without lying about timing

For Vision Trainer:
- During QUEST staircase: shimmer "Calibrating your threshold..." 
- During session prep: shimmer "Preparing your training paradigm..."
- During CSF computation: shimmer "Analyzing your contrast sensitivity..."

### Suggestion Placeholders
When the input is empty, show contextual suggestions:
> "I'm just showing 'describe your tattoo or choose a suggestion below.' And it's showing a nice shimmer text that looks beautiful and it's also telling the user what to do, what's next."

The shimmer on the placeholder text itself — not just during loading, but as an idle-state visual — is a small touch that signals quality.

---

## The Complete Package Stack

### React Native (future Vision Trainer iOS port)

| Package | Purpose | Replaces | Why Better |
|---------|---------|----------|------------|
| **pressto** | Press states + spring physics | RN `Pressable` | One-line swap, gesture handler + reanimated under hood |
| **react-easing** | Fade/crossfade animations | Manual Animated API | App and Flow team, clean API |
| **react-native-reanimated** | CSS keyframe animations, shared values | Animated API | Industry standard, CSS animation support |
| **react-native-gesture-handler** | Touch/gesture handling | RN gesture system | Required by pressto, better gesture system |
| **pulsar** | Haptic feedback patterns | expo-haptics | Software Mansion, composable patterns, better presets |
| **react-native-keyboard-controller** | Keyboard-aware UI + gestures | KeyboardAvoidingView | Only viable option, iOS + Android identical |
| **expo-ui** | Dynamic text input, SwiftUI host | Custom TextInput | Native SwiftUI components in RN |
| **expo-router** | Native transitions (zoom on iOS 18+) | React Navigation | Free native transitions, no JS animation cost |
| **expo-haptics** | Legacy haptic fallback | — | Still works, pressto uses it under hood |

### Web PWA (Vision Trainer NOW)

| Technique | Purpose | Implementation |
|-----------|---------|----------------|
| Framer Motion `whileTap` | Press states | `whileTap={{ scale: 0.96 }}` + spring transition |
| Framer Motion `initial`/`animate` | Fade-in on mount | `initial={{ opacity: 0 }}` → `animate={{ opacity: 1 }}` |
| Framer Motion `AnimatePresence` | Cross-fade toggles | `mode="wait"` + enter/exit animations |
| CSS `box-shadow` transition | Input glow effect | `.has-text { box-shadow: 0 0 32px 4px rgba(...) }` |
| CSS `@keyframes fadeIn` | Image fade-in | `from { opacity: 0 } to { opacity: 1 }` |
| `navigator.vibrate()` | Haptics (Android only) | `navigator.vibrate(10)` for light, pattern for success |
| CSS shimmer animation | Loading states | Gradient animation on skeleton/text elements |
| View Transitions API | Page transitions | Native-feeling route changes |
| `dvh` units + `visualViewport` | Keyboard awareness | Viewport-aware layouts |

---

## Platano Template — Reference Architecture

**What:** Production-ready React Native template for AI image apps. Inkigo (the $20/month app) is built on it.
**URL:** https://codewithbeto.dev/platano
**Price:** $149 one-time (1 production app per license). OR included in Pro Lifetime ($489, unlimited apps + all courses + all templates + Figma files + Discord).
**Discount:** Code `SUMMER26` = 30% off.

### What's Included
- Full Expo SDK 56 source code
- Google Gemini generation via Expo API Routes (model: Gemini 3.1 Flash Image Preview / nanobanana-pro-2)
- RevenueCat subscriptions (weekly + monthly plans, restore purchases)
- Onboarding with before/after demos
- English + Spanish i18n (add more languages easily)
- 9 docs in `docs/` (customization, i18n, RevenueCat, server/API routes, E2E, etc.)
- Figma listing frames for App Store screenshots
- **Claude Code slash commands:** `/setup`, `/rebrand`, `/customize-onboarding`, `/configure-monetization`, `/add-language`
- Lifetime repo access with tagged releases

### Architecture
- No user accounts, no separate backend
- AI runs through Gemini via Expo API Routes (prompts/settings in `src/config/app.ts`)
- Feature flags: hide/enable features from settings, no screen rewrites
- Scaffold CLI: `bunx @codewithbeto/ship`

### Niches It Supports
Tattoo try-on, pet portraits, pro headshots, family portraits, hair color, photo enhancer, product shots, travel edits. Change prompts + theme + copy for your App Store angle.

### Timeline
> "Most builders rebrand in a weekend."

---

## Beto's Full Course Catalog

**Pro Lifetime Access: $489** (code SUMMER26 for 30% off)
Includes:
- All courses (React Native, React + TypeScript, Git & GitHub)
- Platano template (unlimited app licenses)
- All premium templates
- Full GitHub org access (private repos, examples, starter kits)
- All Figma design files
- Exclusive Discord channel with direct access to Beto
- All future courses/resources (lifetime)
- 85+ interactive lessons, 50+ learning hours, 3 complete courses

### Course List
1. **React Native Course** — Build iOS & Android apps with Expo
2. **Master React with TypeScript** — React apps with TypeScript
3. **Master Git & GitHub** — Branches, merges, workflows

### Relevant Blog Posts (free, some paywalled after section 1)
- "How I Make My Apps Feel Premium" — the companion blog to this video
- "Glow Effect on TextInput with Reanimated CSS Animations" — full code for input glow
- "Adding Haptic Feedback to Expo Router Native Tabs" — haptics on NativeTabs
- "6 Expo UI Tips I Learned Building Production Apps" — production gotchas
- "How Inkigo Hit $400 MRR With Zero Ad Spend" — growth strategy
- "5 Things I Always Do Before Launching a New App" — launch checklist
- "How to Control AI Image Editing Results with Nano Banana" — AI image gen
- "Best Claude Skills for Mobile Development" — Claude Code workflow

---

## Vision Trainer — Complete Premium Checklist

### Phase 1: PWA (Framer Motion) — Do NOW when we touch the app next
- [ ] Every button/card: `whileTap={{ scale: 0.96 }}` with spring transition
- [ ] Every screen mount: `initial={{ opacity: 0 }} animate={{ opacity: 1 }}`
- [ ] Every image load: CSS fadeIn keyframe animation
- [ ] Paradigm selection cards: cross-fade on select/deselect (AnimatePresence)
- [ ] Session completion: toast notification with slide-in + auto-dismiss
- [ ] QUEST staircase loading: shimmer text "Calibrating your threshold..."
- [ ] Session prep: shimmer "Preparing your training paradigm..."
- [ ] CSF computation: shimmer "Analyzing your contrast sensitivity..."
- [ ] Progress tab empty state: icon + "Complete your first session to track improvement"
- [ ] Science tab empty state: icon + "Your CSF will appear after first assessment"
- [ ] Session history empty state: icon + "Training history appears here"
- [ ] Input glow effect: CSS box-shadow transition on active inputs (use Baudelaire amber #C49A6C)
- [ ] Android haptics: `navigator.vibrate()` on session complete, toggle, button press
- [ ] Page transitions: Framer Motion route transitions or View Transitions API
- [ ] GradientOrb breathing: already in Baudelaire Protocol — verify it's subtle, not flashy

### Phase 2: React Native Port — When we build the mobile app
- [ ] Replace Framer Motion → pressto (press states) + react-easing (fades) + reanimated (keyframes)
- [ ] Add Pulsar haptics: success on session complete, light on every toggle/button, continuous on threshold slider
- [ ] react-native-keyboard-controller for any text input screens
- [ ] Expo Router native transitions (zoom on iOS 18+)
- [ ] Permission onboarding screens: camera (eye tracking), notifications (session reminders)
- [ ] RevenueCat subscription paywall (reference: Platano architecture)
- [ ] Before/after onboarding demos (show visual improvement examples)
- [ ] Expo UI for dynamic text inputs with `Host ignoreSafeArea="keyboard"`
- [ ] NativeTabs with haptic feedback via screenListeners

### The Standard
Every single interaction in the app should feel intentional. If you tap something and nothing visually/physically responds, that's a bug. If a screen loads and content just appears, that's a bug. If something is loading and there's a spinner instead of shimmer, that's a bug. If there's an empty screen with no guidance, that's a bug.

The bar is $20/month. Act like it.
