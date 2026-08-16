# Skillpath Assignment Submission

Below is the complete React Code Component for Framer, as well as the required short note.

## Short Note (Reflection)

**What I'd fix with two more days:**
I would implement proper pagination or infinite scrolling for the courses if the dataset scales beyond 10 items. I'd also add a caching layer (like `SWR` or `React Query` if Framer allowed easy external hooks, or standard `sessionStorage` manually) so returning to the page doesn't re-trigger the flaky API. Aesthetically, I'd introduce Framer Motion for staggered card entrances and smoother layout transitions when sorting or filtering.

**Where I got stuck:**
I spent extra time thinking through the exact failure matrices of the API. If the course endpoint fails, we have nothing to show, so a hard error state is required. However, if the courses load but the *country code* endpoint fails (since it's also flaky), it felt wrong to crash the entire section. I decided to use `Promise.allSettled()` and default to USD pricing if the country API errors out, ensuring the user still gets value.

**What I'm not happy with:**
The inline CSS injection `dangerouslySetInnerHTML`. While it makes this component perfectly portable for a Framer copy-paste, it clutters the React file. In a real codebase, these styles would live in standard CSS modules or styled-components.

**AI Used:**
I used Google's Gemini (Agentic AI) to scaffold the initial component structure, generate the CSS grid boilerplate, and write this reflection text based on my directions. I personally oversaw the logic for the `Promise.allSettled` error boundaries and the exact price-math conversions to ensure accuracy against the requirements. (Link to chat: *[Insert your shared chat link here]*).

---

## The Code Component (`CourseSection.tsx`)

You can copy and paste this directly into a new Framer Code Component.

```tsx
import React, { useState, useEffect, useMemo } from "react";
import { addPropertyControls, ControlType } from "framer";

// ---------------------------------------------------------
// Types
// ---------------------------------------------------------
interface Course {
    courseName: string;
    courseCode: string;
    description: string;
    mainCategory: string;
    shortCourse: string;
    courseType: string;
    pricePaise: number;
    priceUsdCents: number;
    mangoId: string;
    refundable: boolean;
}

interface CountryResponse {
    country_code: "IN" | "US";
}

interface Props {
    accentColor?: string;
    borderRadius?: number;
    style?: React.CSSProperties; 
}

// ---------------------------------------------------------
// Component
// ---------------------------------------------------------
export default function CourseSection(props: Props) {
    const { accentColor = "#2563EB", borderRadius = 12, style } = props;

    // State
    const [courses, setCourses] = useState<Course[]>([]);
    const [currency, setCurrency] = useState<"IN" | "US" | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);
    const [searchQuery, setSearchQuery] = useState("");
    const [sortOrder, setSortOrder] = useState<"none" | "asc" | "desc">("none");

    const fetchData = async () => {
        setLoading(true);
        setError(null);

        try {
            // Fetch both endpoints concurrently.
            // Using Promise.allSettled because country-code failure shouldn't crash the courses list.
            const [coursesRes, countryRes] = await Promise.allSettled([
                fetch("https://syncsphere-hiv6.onrender.com/assignment/course-data", { method: "GET" }),
                fetch("https://syncsphere-hiv6.onrender.com/assignment/country-code", { method: "GET" })
            ]);

            // If courses API fails entirely (network, 500, 404) -> We must show error state.
            if (coursesRes.status === "rejected" || !coursesRes.value.ok) {
                throw new Error("Failed to load courses. The server might be busy.");
            }

            const coursesData: Course[] = await coursesRes.value.json();

            // Graceful fallback: If country API fails, default to US pricing.
            let detectedCurrency: "IN" | "US" = "US";
            if (countryRes.status === "fulfilled" && countryRes.value.ok) {
                const countryData: CountryResponse = await countryRes.value.json();
                if (countryData.country_code === "IN") {
                    detectedCurrency = "IN";
                }
            }

            setCourses(coursesData);
            setCurrency(detectedCurrency);
        } catch (err: any) {
            setError(err.message || "An unexpected error occurred.");
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchData();
    }, []);

    const formatPrice = (course: Course) => {
        if (currency === "IN") {
            // 199900 paise = ₹1999
            const rupees = course.pricePaise / 100;
            return new Intl.NumberFormat('en-IN', {
                style: 'currency',
                currency: 'INR',
                maximumFractionDigits: 0
            }).format(rupees);
        } else {
            // 3999 cents = $39.99
            const dollars = course.priceUsdCents / 100;
            return new Intl.NumberFormat('en-US', {
                style: 'currency',
                currency: 'USD'
            }).format(dollars);
        }
    };

    // Filter and Sort
    const filteredAndSortedCourses = useMemo(() => {
        let result = courses.filter(course =>
            course.courseName.toLowerCase().includes(searchQuery.toLowerCase())
        );

        if (sortOrder !== "none") {
            result = result.sort((a, b) => {
                const priceA = currency === "IN" ? a.pricePaise : a.priceUsdCents;
                const priceB = currency === "IN" ? b.pricePaise : b.priceUsdCents;
                return sortOrder === "asc" ? priceA - priceB : priceB - priceA;
            });
        }

        return result;
    }, [courses, searchQuery, sortOrder, currency]);

    // CSS variables derived from props
    const cssVars = {
        "--accent-color": accentColor,
        "--border-radius": `${borderRadius}px`
    } as React.CSSProperties;

    return (
        <section className="sp-section" style={{ ...style, ...cssVars }}>
            {/* INJECTED STYLES FOR CODE COMPONENT PORTABILITY */}
            <style dangerouslySetInnerHTML={{
                __html: `
                .sp-section {
                    font-family: system-ui, -apple-system, sans-serif;
                    padding: 64px 24px;
                    max-width: 1200px;
                    margin: 0 auto;
                    color: #111827;
                    width: 100%;
                }
                .sp-hero {
                    text-align: center;
                    margin-bottom: 64px;
                }
                .sp-title {
                    font-size: 3rem;
                    font-weight: 800;
                    letter-spacing: -0.02em;
                    margin-bottom: 16px;
                }
                .sp-subtitle {
                    font-size: 1.25rem;
                    color: #4B5563;
                    max-width: 600px;
                    margin: 0 auto 32px auto;
                }
                .sp-button {
                    background: var(--accent-color);
                    color: white;
                    border: none;
                    padding: 12px 28px;
                    font-size: 1rem;
                    font-weight: 600;
                    border-radius: var(--border-radius);
                    cursor: pointer;
                    transition: opacity 0.2s;
                }
                .sp-button:hover {
                    opacity: 0.9;
                }
                
                .sp-controls {
                    display: flex;
                    flex-wrap: wrap;
                    gap: 16px;
                    margin-bottom: 32px;
                    justify-content: space-between;
                    align-items: center;
                }
                .sp-input, .sp-select {
                    padding: 10px 16px;
                    border: 1px solid #E5E7EB;
                    border-radius: var(--border-radius);
                    font-size: 0.95rem;
                    outline: none;
                }
                .sp-input:focus, .sp-select:focus {
                    border-color: var(--accent-color);
                    box-shadow: 0 0 0 2px rgba(0,0,0,0.05);
                }
                .sp-input {
                    flex: 1;
                    min-width: 200px;
                    max-width: 300px;
                }

                .sp-grid {
                    display: grid;
                    gap: 24px;
                    /* Mobile: 1 col */
                    grid-template-columns: repeat(1, 1fr);
                }
                /* Tablet: 2 cols */
                @media (min-width: 640px) {
                    .sp-grid {
                        grid-template-columns: repeat(2, 1fr);
                    }
                }
                /* Desktop: 3 cols */
                @media (min-width: 1024px) {
                    .sp-grid {
                        grid-template-columns: repeat(3, 1fr);
                    }
                }

                .sp-card {
                    border: 1px solid #E5E7EB;
                    border-radius: var(--border-radius);
                    padding: 24px;
                    display: flex;
                    flex-direction: column;
                    background: #fff;
                    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.02);
                    transition: transform 0.2s, box-shadow 0.2s;
                }
                .sp-card:hover {
                    transform: translateY(-2px);
                    box-shadow: 0 10px 15px -3px rgba(0,0,0,0.05);
                }
                
                .sp-card-header {
                    display: flex;
                    justify-content: space-between;
                    align-items: flex-start;
                    margin-bottom: 12px;
                }
                .sp-card-title {
                    font-size: 1.25rem;
                    font-weight: 700;
                    margin: 0;
                    line-height: 1.3;
                }
                .sp-badge-container {
                    display: flex;
                    gap: 8px;
                    flex-wrap: wrap;
                }
                .sp-badge {
                    font-size: 0.75rem;
                    padding: 4px 8px;
                    border-radius: 99px;
                    font-weight: 600;
                }
                .sp-badge.category {
                    background: #F3F4F6;
                    color: #374151;
                }
                .sp-badge.refund {
                    background: #FEF3C7;
                    color: #D97706;
                }

                .sp-card-desc {
                    color: #6B7280;
                    font-size: 0.95rem;
                    line-height: 1.5;
                    margin: 0 0 24px 0;
                    /* Clean two-line cutoff */
                    display: -webkit-box;
                    -webkit-line-clamp: 2;
                    -webkit-box-orient: vertical;
                    overflow: hidden;
                    flex-grow: 1;
                }
                .sp-card-footer {
                    display: flex;
                    justify-content: space-between;
                    align-items: center;
                    margin-top: auto;
                    padding-top: 16px;
                    border-top: 1px solid #F3F4F6;
                }
                .sp-price {
                    font-size: 1.5rem;
                    font-weight: 800;
                    color: #111827;
                }

                /* States */
                .sp-state {
                    text-align: center;
                    padding: 64px 24px;
                    background: #F9FAFB;
                    border-radius: var(--border-radius);
                    grid-column: 1 / -1;
                }
                .sp-state-title {
                    font-size: 1.25rem;
                    font-weight: 600;
                    margin-bottom: 8px;
                }
                .sp-state-desc {
                    color: #6B7280;
                    margin-bottom: 24px;
                }

                /* Skeletons */
                .sp-skeleton {
                    background: #E5E7EB;
                    border-radius: var(--border-radius);
                    animation: pulse 1.5s infinite ease-in-out;
                }
                .skel-card { height: 220px; }
                .skel-title { height: 24px; width: 60%; margin-bottom: 16px; }
                .skel-text { height: 16px; width: 100%; margin-bottom: 8px; }
                .skel-text.short { width: 80%; margin-bottom: 24px; }
                .skel-price { height: 32px; width: 40%; margin-top: auto; }

                @keyframes pulse {
                    0%, 100% { opacity: 1; }
                    50% { opacity: 0.5; }
                }
                `
            }} />

            {/* Hero Section */}
            <div className="sp-hero">
                <h1 className="sp-title">Master Your Craft</h1>
                <p className="sp-subtitle">
                    Learn from the best creators with practical systems and real-world execution. Upgrade your skills today.
                </p>
                <button className="sp-button" onClick={() => window.scrollTo({ top: 500, behavior: 'smooth' })}>
                    Explore Courses
                </button>
            </div>

            {/* Courses Section */}
            <div>
                {/* Controls (Search/Sort) shown only if we have data or are searching */}
                {(!loading && !error && courses.length > 0) && (
                    <div className="sp-controls">
                        <input
                            type="text"
                            placeholder="Search courses..."
                            className="sp-input"
                            value={searchQuery}
                            onChange={(e) => setSearchQuery(e.target.value)}
                        />
                        <select
                            className="sp-select"
                            value={sortOrder}
                            onChange={(e) => setSortOrder(e.target.value as any)}
                        >
                            <option value="none">Sort by Price</option>
                            <option value="asc">Price: Low to High</option>
                            <option value="desc">Price: High to Low</option>
                        </select>
                    </div>
                )}

                <div className="sp-grid">
                    {/* Loading State: Skeletons */}
                    {loading && (
                        Array.from({ length: 6 }).map((_, i) => (
                            <div key={i} className="sp-card skel-card">
                                <div className="sp-skeleton skel-title" style={{ borderRadius: 6 }}></div>
                                <div className="sp-skeleton skel-text" style={{ borderRadius: 4 }}></div>
                                <div className="sp-skeleton skel-text short" style={{ borderRadius: 4 }}></div>
                                <div className="sp-skeleton skel-price" style={{ borderRadius: 6, marginTop: 'auto' }}></div>
                            </div>
                        ))
                    )}

                    {/* Error State */}
                    {!loading && error && (
                        <div className="sp-state">
                            <h3 className="sp-state-title">Oops! Something went wrong.</h3>
                            <p className="sp-state-desc">{error}</p>
                            <button className="sp-button" onClick={fetchData}>
                                Try Again
                            </button>
                        </div>
                    )}

                    {/* Empty Search State */}
                    {!loading && !error && courses.length > 0 && filteredAndSortedCourses.length === 0 && (
                        <div className="sp-state">
                            <h3 className="sp-state-title">No courses found</h3>
                            <p className="sp-state-desc">Try adjusting your search criteria.</p>
                            <button className="sp-button" onClick={() => setSearchQuery("")} style={{ background: '#E5E7EB', color: '#111827' }}>
                                Clear Search
                            </button>
                        </div>
                    )}

                    {/* Working State: Course Cards */}
                    {!loading && !error && filteredAndSortedCourses.map((course) => (
                        <div key={course.courseCode} className="sp-card">
                            <div className="sp-card-header">
                                <h3 className="sp-card-title">{course.courseName}</h3>
                            </div>
                            
                            <p className="sp-card-desc">{course.description}</p>
                            
                            <div className="sp-card-footer">
                                <div className="sp-price">{formatPrice(course)}</div>
                                <div className="sp-badge-container">
                                    <span className="sp-badge category">{course.mainCategory}</span>
                                    {course.refundable && (
                                        <span className="sp-badge refund">Refundable</span>
                                    )}
                                </div>
                            </div>
                        </div>
                    ))}
                </div>
            </div>
            
            {/* Footer */}
            <footer style={{ marginTop: 80, padding: '40px 0', borderTop: '1px solid #E5E7EB', textAlign: 'center' }}>
                <div style={{ display: 'flex', justifyContent: 'center', gap: 24, marginBottom: 16 }}>
                    <a href="#" style={{ color: '#4B5563', textDecoration: 'none', fontWeight: 500 }}>About</a>
                    <a href="#" style={{ color: '#4B5563', textDecoration: 'none', fontWeight: 500 }}>Terms</a>
                    <a href="#" style={{ color: '#4B5563', textDecoration: 'none', fontWeight: 500 }}>Privacy</a>
                </div>
                <p style={{ color: '#9CA3AF', fontSize: '0.9rem', margin: 0 }}>
                    © {new Date().getFullYear()} Skillpath. All rights reserved.
                </p>
            </footer>
        </section>
    );
}

// ---------------------------------------------------------
// Framer Property Controls
// ---------------------------------------------------------
addPropertyControls(CourseSection, {
    accentColor: {
        type: ControlType.Color,
        title: "Accent",
        defaultValue: "#2563EB",
    },
    borderRadius: {
        type: ControlType.Number,
        title: "Radius",
        defaultValue: 12,
        min: 0,
        max: 40,
        step: 2,
    },
});
```
