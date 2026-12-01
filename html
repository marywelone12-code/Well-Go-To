import { createFileRoute, Link } from "@tanstack/react-router";
import { BrandName } from "@/components/site/BrandName";
import { motion, useScroll, useTransform } from "motion/react";
import { ArrowDown, ArrowRight, ArrowUpRight, Gift, Plane, QrCode, Sparkles, Timer } from "lucide-react";
import { useRef } from "react";
import hero from "@/assets/hero-lagoon.jpg";
import revealBox from "@/assets/goto-reveal-box.jpg";
import terrace from "@/assets/terrace-sunset.jpg";
import reunion from "@/assets/go-home-reunion.jpg";
import founder from "@/assets/founder-mary-welone-portrait.jpg.asset.json";
import { Button } from "@/components/ui/button";
import { HeroSearch } from "@/components/site/HeroSearch";
import { ItineraryExplorer } from "@/components/site/ItineraryExplorer";
import { Reveal, SectionHeading } from "@/components/site/Reveal";
import { TrustSection } from "@/components/site/SiteFooter";
import { IconHome } from "@/components/site/icons";
import { CONTACT, STEPS, getService } from "@/data/site";

export const Route = createFileRoute("/")({
  staticData: { sitemap: true },
  head: () => ({
    meta: [
      { title: "WELL GO-TO Travel & Tours — Give well. Travel well." },
      {
        name: "description",
        content:
          "Thoughtful trips, travel gifts, OFW homecomings and team rewards — planned end to end by WELL GO-TO. Your go-to for wherever you're going.",
      },
      { property: "og:title", content: "WELL GO-TO Travel & Tours — Give well. Travel well." },
      {
        property: "og:description",
        content: "Thoughtful trips, travel gifts, OFW homecomings and team rewards — planned end to end.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
    links: [{ rel: "canonical", href: "/" }],
  }),
  component: Index,
});

const ease = [0.16, 1, 0.3, 1] as const;

function Hero() {
  const ref = useRef<HTMLElement>(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start start", "end start"] });
  const imgY = useTransform(scrollYProgress, [0, 1], ["0%", "25%"]);
  const contentY = useTransform(scrollYProgress, [0, 1], ["0%", "40%"]);
  const fade = useTransform(scrollYProgress, [0, 0.7], [1, 0]);

  const line1 = ["Give", "well."];
  const line2 = ["Travel", "well."];

  return (
    <section ref={ref} className="grain relative flex min-h-[100svh] items-center overflow-hidden bg-teal-deep">
      <motion.img
        src={hero}
        alt="Golden-hour lagoon framed by limestone cliffs in Palawan, Philippines"
        width={1920}
        height={1088}
        fetchPriority="high"
        style={{ y: imgY }}
        initial={{ scale: 1.18 }}
        animate={{ scale: 1.05 }}
        transition={{ duration: 3, ease }}
        className="absolute inset-0 h-full w-full object-cover"
      />
      <div className="bg-hero-overlay absolute inset-0" />

      <motion.div
        style={{ y: contentY, opacity: fade }}
        className="relative mx-auto w-full max-w-7xl px-5 pt-32 pb-24 text-center sm:px-8"
      >
        <motion.p
          initial={{ opacity: 0, letterSpacing: "0.6em" }}
          animate={{ opacity: 1, letterSpacing: "0.32em" }}
          transition={{ duration: 1.4, delay: 0.2, ease }}
          className="eyebrow text-on-dark-muted"
        >
          People · Places · Experiences
        </motion.p>

        <h1 className="mt-6 font-display text-[3.4rem] leading-[0.95] font-semibold text-on-dark sm:text-8xl lg:text-[8.5rem]">
          <span className="block overflow-hidden pb-2">
            {line1.map((w, i) => (
              <motion.span
                key={w}
                className="mr-[0.25em] inline-block"
                initial={{ y: "110%" }}
                animate={{ y: 0 }}
                transition={{ duration: 1.1, delay: 0.35 + i * 0.12, ease }}
              >
                {w}
              </motion.span>
            ))}
          </span>
          <span className="block overflow-hidden pb-3">
            {line2.map((w, i) => (
              <motion.span
                key={w}
                className={`mr-[0.25em] inline-block ${i === 0 ? "italic font-normal text-sun-gradient" : ""}`}
                initial={{ y: "110%" }}
                animate={{ y: 0 }}
                transition={{ duration: 1.1, delay: 0.6 + i * 0.12, ease }}
              >
                {w}
              </motion.span>
            ))}
          </span>
        </h1>

        <motion.p
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1, delay: 1, ease }}
          className="mx-auto mt-6 max-w-xl text-base leading-relaxed text-on-dark/85 sm:text-lg"
        >
          {CONTACT.promise} Thoughtful trips and travel gifts — planned end to end, so you can simply enjoy the giving.
        </motion.p>

        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1.1, delay: 1.2, ease }}
          className="mt-10 sm:mt-12"
        >
          <HeroSearch />
        </motion.div>
      </motion.div>

      <motion.a
        href="#journeys"
        aria-label="Scroll to curated journeys"
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        transition={{ delay: 2 }}
        className="absolute bottom-6 left-1/2 hidden -translate-x-1/2 flex-col items-center gap-2 text-on-dark-muted sm:flex"
      >
        <span className="eyebrow text-[0.58rem]">Scroll</span>
        <ArrowDown className="h-4 w-4 animate-float-slow" />
      </motion.a>
    </section>
  );
}

function Marquee() {
  const words = ["Give well", "Travel well", "People", "Places", "Experiences", "A brighter tomorrow"];
  return (
    <div className="overflow-hidden border-y border-border bg-cream py-6" aria-hidden>
      <div className="flex w-max animate-marquee gap-12">
        {[...words, ...words, ...words, ...words].map((w, i) => (
          <span key={i} className="flex items-center gap-12 font-display text-3xl whitespace-nowrap text-teal/80 italic sm:text-4xl">
            {w}
            <span className="h-2 w-2 rounded-full bg-gold" />
          </span>
        ))}
      </div>
    </div>
  );
}

function ServicesBento() {
  const order = ["go-to-you", "go-to-someone", "go-home", "go-to-business", "well-deserved-team", "go-to-reveal", "well-supported"] as const;
  const spans: Record<string, string> = {
    "go-home": "lg:col-span-2 lg:row-span-2 min-h-[28rem] lg:min-h-0",
    "go-to-reveal": "lg:col-span-2",
  };
  return (
    <section aria-labelledby="services-title" className="py-24 sm:py-32">
      <div className="mx-auto max-w-7xl px-5 sm:px-8">
        <div className="flex flex-col gap-8 lg:flex-row lg:items-end lg:justify-between">
          <SectionHeading
            eyebrow="Find your Go-To"
            title={<span id="services-title">Whatever the occasion, <em className="font-normal">there is a fit.</em></span>}
            lede="Three ways to go — for you, for gifting, for business — and seven ways we make it happen."
          />
          <Reveal>
            <Button asChild variant="line" size="xl">
              <Link to="/experiences">
                All experiences <ArrowRight />
              </Link>
            </Button>
          </Reveal>
        </div>

        <div className="mt-14 grid auto-rows-[minmax(18rem,auto)] gap-4 sm:grid-cols-2 lg:auto-rows-[18rem] lg:grid-cols-4">
          {order.map((slug, i) => {
            const s = getService(slug);
            return (
              <Reveal key={slug} delay={(i % 4) * 0.08} className={spans[slug] ?? ""}>
                <Link
                  to="/experiences"
                  hash={slug}
                  className="group relative flex h-full flex-col justify-end overflow-hidden rounded-[1.75rem] bg-teal p-6 shadow-soft transition-shadow duration-700 hover:shadow-lift sm:p-7"
                >
                  <img
                    src={s.image}
                    alt=""
                    loading="lazy"
                    className="absolute inset-0 h-full w-full object-cover opacity-90 transition-transform duration-[1.6s] ease-[cubic-bezier(0.16,1,0.3,1)] group-hover:scale-[1.08]"
                  />
                  <div className="bg-card-overlay absolute inset-0" />
                  {slug === "go-home" && (
                    <span className="bg-sun absolute top-5 left-5 flex items-center gap-1.5 rounded-full px-3.5 py-1.5 text-[0.68rem] font-bold tracking-wider text-teal-deep uppercase">
                      <IconHome className="h-4 w-4" /> New · For OFWs
                    </span>
                  )}
                  <span className="absolute top-5 right-5 grid h-11 w-11 place-items-center rounded-full glass-dark text-on-dark transition-all duration-500 group-hover:rotate-45 group-hover:bg-on-dark group-hover:text-teal">
                    <ArrowUpRight className="h-5 w-5" />
                  </span>
                  <div className="relative">
                    <p className="eyebrow text-[0.6rem] text-gold">{s.audience}</p>
                    <h3 className={`mt-2 font-display font-semibold text-on-dark ${slug === "go-home" ? "text-4xl sm:text-5xl" : "text-2xl"}`}>
                      {s.name}
                    </h3>
                    <p className={`mt-2 text-sm leading-relaxed text-on-dark-muted ${slug === "go-home" ? "max-w-md" : "line-clamp-2"}`}>
                      {slug === "go-home" ? s.summary : s.headline}
                    </p>
                  </div>
                </Link>
              </Reveal>
            );
          })}
        </div>
      </div>
    </section>
  );
}

function EditorialReveal() {
  const ref = useRef<HTMLDivElement>(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "end start"] });
  const yBig = useTransform(scrollYProgress, [0, 1], ["6%", "-6%"]);
  const ySmall = useTransform(scrollYProgress, [0, 1], ["30%", "-30%"]);
  const reveal = getService("go-to-reveal");
  const methods = [
    { icon: Gift, label: "Premium GO-TO Box" },
    { icon: Sparkles, label: "Scratch to reveal" },
    { icon: QrCode, label: "Digital QR reveal" },
    { icon: Timer, label: "Destination clues & countdown" },
  ];
  return (
    <section aria-labelledby="editorial-title" className="overflow-hidden bg-sand py-24 sm:py-36">
      <div ref={ref} className="mx-auto grid max-w-7xl gap-16 px-5 sm:px-8 lg:grid-cols-[1.15fr_1fr] lg:gap-24">
        <div className="relative">
          <motion.div style={{ y: yBig }} className="relative aspect-[4/5] overflow-hidden rounded-[2rem] shadow-lift lg:mr-16">
            <img src={revealBox} alt="A deep teal WELL GO-TO gift box with a gold scratch card and boarding pass" loading="lazy" width={1024} height={1280} className="h-full w-full object-cover" />
          </motion.div>
          <motion.div
            style={{ y: ySmall }}
            className="absolute -right-2 -bottom-10 w-[46%] overflow-hidden rounded-[1.5rem] border-[6px] border-sand shadow-float sm:-bottom-16 lg:right-0"
          >
            <img src={terrace} alt="Sunset terrace overlooking the sea — the revealed destination" loading="lazy" width={1024} height={1280} className="aspect-[4/5] w-full object-cover" />
          </motion.div>
          <div className="absolute top-8 -left-3 rotate-[-6deg] rounded-full bg-teal px-5 py-2.5 text-on-dark shadow-lift sm:-left-6">
            <span className="eyebrow text-[0.6rem] text-gold">Signature</span>
            <span className="ml-2 font-display text-lg italic">Go-To Reveal</span>
          </div>
        </div>

        <div className="flex flex-col justify-center">
          <Reveal>
            <p className="eyebrow flex items-center gap-3 text-gold">
              <span className="h-px w-8 bg-gold" /> The signature journey · No. 06
            </p>
            <h2 id="editorial-title" className="mt-5 text-5xl leading-[0.98] font-semibold text-teal sm:text-6xl lg:text-7xl">
              The surprise starts <em className="font-normal text-gold">before</em> the trip.
            </h2>
          </Reveal>
          <Reveal delay={0.1}>
            <p className="mt-8 text-lg leading-relaxed text-charcoal/80 first-letter:float-left first-letter:mr-3 first-letter:font-display first-letter:text-7xl first-letter:leading-[0.8] first-letter:text-teal">
              {reveal.summary} A box arrives. A card is scratched. A countdown begins. Somewhere between the gasp and the
              first boarding call, a gift becomes a story they will tell for years — and we have quietly handled every
              detail in between.
            </p>
          </Reveal>
          <Reveal delay={0.2}>
            <blockquote className="mt-10 border-l-2 border-gold pl-6 font-display text-2xl leading-snug text-teal italic">
              “<BrandName /> plans the trip, so you can enjoy the giving.”
            </blockquote>
          </Reveal>
          <Reveal delay={0.25}>
            <ul className="mt-10 grid grid-cols-2 gap-3">
              {methods.map(({ icon: Icon, label }) => (
                <li key={label} className="flex items-center gap-3 rounded-2xl bg-card px-4 py-3.5 text-sm font-medium text-teal shadow-soft">
                  <Icon className="h-5 w-5 shrink-0 text-mint" /> {label}
                </li>
              ))}
            </ul>
            <div className="mt-10 flex flex-wrap gap-3">
              <Button asChild variant="teal" size="xl">
                <Link to="/plan" search={{ service: "Go-To Reveal" }}>
                  Design a reveal <ArrowUpRight />
                </Link>
              </Button>
              <Button asChild variant="line" size="xl">
                <Link to="/experiences" hash="go-to-reveal">How it works</Link>
              </Button>
            </div>
          </Reveal>
        </div>
      </div>
    </section>
  );
}

function GoHome() {
  const s = getService("go-home");
  return (
    <section aria-labelledby="gohome-title" className="bg-teal-gradient grain relative overflow-hidden text-on-dark">
      <div className="mx-auto grid max-w-7xl lg:grid-cols-2">
        <div className="relative min-h-[26rem] lg:order-2 lg:min-h-[44rem]">
          <img src={reunion} alt="An OFW mother embracing her children and husband at airport arrivals" loading="lazy" width={1024} height={1280} className="absolute inset-0 h-full w-full object-cover" />
          <div className="absolute inset-0 bg-gradient-to-t from-teal-deep/80 via-transparent to-transparent lg:bg-gradient-to-r lg:from-teal-deep lg:via-teal-deep/10" />
        </div>
        <div className="relative flex flex-col justify-center px-5 py-20 sm:px-8 lg:py-28 lg:pr-16">
          <Reveal>
            <span className="bg-sun inline-flex w-fit items-center gap-2 rounded-full px-4 py-1.5 text-[0.7rem] font-bold tracking-wider text-teal-deep uppercase">
              <IconHome className="h-4 w-4" /> Go Home · For OFWs
            </span>
            <p className="mt-8 font-display text-2xl text-gold italic">Uwi na tayo.</p>
            <h2 id="gohome-title" className="mt-2 text-5xl leading-[0.98] font-semibold sm:text-6xl">
              {s.headline}
            </h2>
            <p className="mt-6 max-w-lg text-lg leading-relaxed text-on-dark-muted">{s.summary}</p>
          </Reveal>
          <Reveal delay={0.15}>
            <ul className="mt-10 grid gap-x-8 gap-y-4 sm:grid-cols-2">
              {s.includes.map((item) => (
                <li key={item} className="flex items-start gap-3 text-sm text-on-dark/90">
                  <Plane className="mt-0.5 h-4 w-4 shrink-0 -rotate-45 text-mint" /> {item}
                </li>
              ))}
            </ul>
            <div className="mt-12 flex flex-wrap gap-3">
              <Button asChild variant="sun" size="hero">
                <Link to="/plan" search={{ service: "Go Home" }}>
                  Plan my trip home <ArrowUpRight />
                </Link>
              </Button>
              <Button asChild variant="glass" size="hero">
                <Link to="/plan" search={{ service: "Go Home", destination: "Send a loved one home" }}>Send someone home</Link>
              </Button>
            </div>
          </Reveal>
        </div>
      </div>
    </section>
  );
}

function HowItWorks() {
  return (
    <section aria-labelledby="how-title" className="py-24 sm:py-32">
      <div className="mx-auto max-w-7xl px-5 sm:px-8">
        <SectionHeading
          align="center"
          eyebrow="How it works"
          title={<span id="how-title">From idea to arrival, <em className="font-normal">nothing is left to chance.</em></span>}
        />
        <ol className="relative mt-16 grid gap-10 sm:grid-cols-2 lg:grid-cols-4 lg:gap-8">
          <motion.span
            aria-hidden
            initial={{ scaleX: 0 }}
            whileInView={{ scaleX: 1 }}
            viewport={{ once: true }}
            transition={{ duration: 1.6, ease }}
            className="horizon-line absolute top-7 right-[12%] left-[12%] hidden origin-left lg:block"
          />
          {STEPS.map((st, i) => (
            <Reveal key={st.title} delay={i * 0.15} className="relative text-center">
              <span className="relative mx-auto grid h-14 w-14 place-items-center rounded-full border border-gold/50 bg-cream font-display text-xl text-teal shadow-soft">
                {i + 1}
              </span>
              <h3 className="mt-6 font-display text-3xl text-teal">{st.title}</h3>
              <p className="mx-auto mt-2 max-w-[16rem] text-sm leading-relaxed text-muted-foreground">{st.line}</p>
            </Reveal>
          ))}
        </ol>
      </div>
    </section>
  );
}

function FounderNote() {
  return (
    <section aria-label="A note from our founder" className="pb-24 sm:pb-32">
      <div className="mx-auto max-w-7xl px-5 sm:px-8">
        <Reveal className="grid items-center gap-10 overflow-hidden rounded-[2rem] bg-card p-6 shadow-soft sm:p-10 lg:grid-cols-[0.8fr_1.4fr] lg:gap-16 lg:p-14">
          <div className="relative mx-auto aspect-[4/5] w-full max-w-sm overflow-hidden rounded-[1.5rem]">
            <img src={founder.url} alt={`${CONTACT.founder}, ${CONTACT.founderTitle} of WELL GO-TO`} loading="lazy" className="h-full w-full object-cover object-top" />
          </div>
          <div>
            <p className="eyebrow flex items-center gap-3 text-gold">
              <span className="h-px w-8 bg-gold" /> Built by a people person
            </p>
            <blockquote className="mt-6 font-display text-3xl leading-snug text-teal sm:text-4xl">
              “I wanted to build something of my own that brings together what I love: people, travel, adventure, and
              thoughtful giving.”
            </blockquote>
            <p className="mt-8 font-semibold text-charcoal">{CONTACT.founder}</p>
            <p className="text-sm text-muted-foreground">{CONTACT.founderTitle}</p>
            <Button asChild variant="line" size="xl" className="mt-8">
              <Link to="/about">
                Read our story <ArrowRight />
              </Link>
            </Button>
          </div>
        </Reveal>
      </div>
    </section>
  );
}

function Index() {
  return (
    <>
      <Hero />
      <section aria-labelledby="journeys-title" className="pt-10 pb-24 sm:pt-14 sm:pb-32">
        <div className="mx-auto max-w-7xl px-5 sm:px-8">
          <ItineraryExplorer>
            <div className="mt-16 flex flex-col gap-6 sm:mt-20 lg:flex-row lg:items-end lg:justify-between">
              <SectionHeading
                eyebrow="Curated journeys"
                title={<span id="journeys-title">Places worth <em className="font-normal">going for.</em></span>}
                lede="A few of the trips we love to plan. Each one is shaped around who it's for, and why."
              />
              <Reveal>
                <Button asChild variant="line" size="xl">
                  <Link to="/destinations">
                    All destinations <ArrowRight />
                  </Link>
                </Button>
              </Reveal>
            </div>
          </ItineraryExplorer>
        </div>
      </section>
      <Marquee />
      <ServicesBento />
      <EditorialReveal />
      <GoHome />
      <HowItWorks />
      <FounderNote />
      <TrustSection />
    </>
  );
}
