---
title: "News"
draft: true
---

<style>
    div.news {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(min(320px, 100%), 1fr));
        grid-column-gap: 24px;
        grid-row-gap: 24px;
    }
    .announce {
        /*border: 1px solid;*/
        display: flex;
        flex-direction: column;
    }

    .announce .content {
        padding: 0 0rem 1rem 0rem;
        display: flex;
        flex-direction: column;
        flex-grow: 1;
    }

    .announce .content h3 {
        margin-bottom: 0px;
    }
    .announce img {
        width: 100%;
        aspect-ratio: 2/1;
        object-fit: cover;
        object-position: 100% 0;
    }

    p {
        font-size: 1rem;
    }

    .link-button {
        display: inline-block;
        padding: 0.5rem 1rem;
        border: 1px solid;
        border-radius: 24px;
        margin-top: auto;
        align-self: flex-start;
        text-decoration: none !important;
    }
</style>

<!-- One block per announcement, newest first. Remove the ones that are not out yet. Images are twice as wide as high. -->
<div class="news">
    <div class="announce">
        <a href="/bursaries/">
            <img src="/images/announce/placeholder.svg" alt="[NUMBER OF] CHR[YEAR] Bursaries Available">
        </a>
        <div class="content">
            <h3>[NUMBER OF] CHR[YEAR] Bursaries Available</h3>
            <p>
                [SPONSOR] is offering [NUMBER OF] bursaries of [AMOUNT] each to support eligible early-career researchers presenting at CHR[YEAR] in [LOCATION]. Applications close on [DATE: bursary deadline].
            </p>
            <a class="link-button" href="/bursaries/" aria-label="Read about CHR[YEAR] bursaries and how to apply">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="/keynotes/">
            <img src="/images/announce/placeholder.svg" alt="Keynote Speakers Announced">
        </a>
        <div class="content">
            <h3>Keynote Speakers Announced</h3>
            <p>
                We are delighted to announce the first keynote speakers for <strong>CHR[YEAR]</strong>: <strong>[NAME]</strong> ([AFFILIATION]) and <strong>[NAME]</strong> ([AFFILIATION]). Their work spans ...
            </p>
            <a class="link-button" href="/keynotes/" aria-label="Read more about the keynote speakers">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="/cfp/">
            <img src="/images/announce/placeholder.svg" alt="Call for Papers">
        </a>
        <div class="content">
            <h3>Call for Papers</h3>
            <p>
                The Call for Papers for the Computational Humanities Research [YEAR] conference is now open. CHR[YEAR] continues its tradition of providing a dedicated platform for presenting computational work that bridges formal methods and traditional inquiry in the arts and humanities...
            </p>
            <a class="link-button" href="/cfp/" aria-label="Read the Call for Papers">
                Read More
            </a>
        </div>
    </div>
</div>
