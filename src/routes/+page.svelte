<script>
    let { data } = $props();
</script>


<section id="home">
   <header>
        <nav class="nav-head">
            <span>J.</span>
            <div class="wrapper">
                <a href="#home">Home</a>
                <a href="#about">Over Mij</a>
                <a href="">
                    <img src="/svg/icon-menu.svg">
                </a>
            </div>
        </nav>
    </header>

    <div class="intro">
        <p>Profielkaart - FDND Sprint 13</p>
        <h1>JUUL</h1>
        <p>Fontend Developer & Entrepeneur</p>
    </div>

    <a href="mailto:jpdavelaar@gmail.com">
        <img src="/svg/icon-mail.svg" alt="mail">
    </a>
</section>


<section id="about">
    <div class="overkop">
        <div class="kop">
            <h2>Over Mij</h2>
            <p>Student Frontend Design & Development aan de Hogeschool van Amsterdam.</p>
        </div>
        

        <div class="grid">
            <article>
                <p>01</p>
                <p>Frontend</p>
                <p>HTML, CSS, JavaScript, Svelte</p>
            </article>
        
            <article>
                <p>02</p>
                <p>UI/UX Design</p>
                <p>Websites, Apps, Products</p>
            </article>

            <article>
                <p>03</p>
                <p>API's & Data</p>
                <p>Dynamische data koppelen</p>
            </article>

            <article>
                <p>04</p>
                <p>Frameworks</p>
                <p>SvelteKit, Angular, react & next.js, 11ty</p>
            </article>
        </div>
    </div>

    <h3>Wat weetjes over mij</h3>
        <dl class="facts">
            <article>
                <a href="https://nl.wikipedia.org/wiki/The_Wolf_of_Wall_Street_(2013)">
                    <dt>Favoriete film</dt>
                    <dd>{data.person.fav_movie}</dd>
                </a>
            </article>

            <article>
                <a href="https://open.spotify.com/intl-nl/track/6Tsu3OsuMz4KEGKbOYd6A0">
                    <dt>Favoriete muziek genre</dt>
                    <dd>90's HipHop</dd>
                </a>
            </article>

            <article>
                <a href="https://nl.wikipedia.org/wiki/Leiden">
                    <dt>Woonplaats</dt>
                    <dd>Voorhout</dd>
                </a>
            </article>

        </dl>
</section>

<style>

    #home {
        box-sizing: border-box;
        min-height: 100svh;
        padding: 15px 25px;
        background-color: var(--primary-color);
        scroll-snap-align: start;
    }

    #about {
        box-sizing: border-box;
        min-height: 100svh;
        padding: 15px 25px;
        scroll-snap-align: start;
    }

    .nav-head {
        display: flex;
        flex-direction: row;
        justify-content: space-between;
    }

    .intro {
        display: flex;
        flex-direction: column;
        padding: 11rem 0;

        @media( width > 500px) {
        align-items: center;
        }
    }

    .wrapper {
        display: flex;
        gap: 2rem;
    }

    .grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(150px, 300px));
        gap: 1rem;
        justify-content: end;

    }

       @media (width > 600px) {
            .overkop {
            display: flex;
            gap: 3rem;
            align-items: start;
        }
    }

    .facts {
        display: flex;
        flex-direction: column;
        gap: 2rem;

        @media (width > 500px){
            flex-direction: row;
        }
    }

    a {
        text-decoration: none;
        color: var(--text-color);
    }

    img {
        width: 1.5rem;
    }

    .nav-head span {
		font-size: 1.25em;	
    }

    article {
        background-color: var(--primary-color);
        border:solid 2px rgb(from var(--border-color) r g b / 30%);
        padding: .5rem;
    }


    h3 {
        padding-top: 5rem;
    }

    dt {
        font-weight: 800;
    }

    dd {
        margin: 0;
    }

    /* Scroll-animaties
       Gebaseerd op de "Image reveal" en "Contact list" demo's van Chrome for Developers:
       https://developer.chrome.com/docs/css-ui/scroll-driven-animations */

    @keyframes hero-out {
        to {
            opacity: 0;
            translate: 0 -4rem;
            scale: 0.95;
        }
    }

    @keyframes reveal {
        from {
            opacity: 0;
            translate: 0 2rem;
            scale: 0.97;
        }
    }

    @supports (animation-timeline: view()) {
        @media (prefers-reduced-motion: no-preference) {
            .intro {
                animation: hero-out linear both;
                animation-timeline: scroll(root);
                animation-range: 0 70svh;
            }

            .kop,
            .grid article,
            h3,
            .facts article {
                animation: reveal ease-out both;
                animation-timeline: view();
                animation-range: entry 10% cover 30%;
            }

            .grid article:nth-child(even) {
                animation-range: entry 20% cover 40%;
            }
        }
    }

</style>

