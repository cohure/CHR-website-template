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

<!-- Copy this block for every announcement, newest first. -->
<div class="news">
    <div class="announce">
        <div class="content">
            <h3>CHR[YEAR] will take place in [LOCATION]</h3>
            <p>
                The [NUMBER] edition of the Computational Humanities Research conference will take place on [DATE].
            </p>
            <a class="link-button" href="/about/" aria-label="Read more about CHR[YEAR]">Read More</a>
        </div>
    </div>
</div>
