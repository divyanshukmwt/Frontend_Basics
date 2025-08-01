#page3 {
    height: 100%;
    width: 100%;
}

#middletext {
    display: flex;
    align-items: center;
    justify-content: center;
}

#middletext h2 {
    text-align: center;
    width: fit-content;
    padding: 10px 20px;
    background-color: black;
    color: white;
    border-radius: 50px;
    font-size: 1.2vw;
    font-family: "Work Sans", sans-serif;
    font-weight: 500;
    cursor: pointer;
}

#middletext h2:hover {
    background-color: #565564;
}

/* Scrolling section */
#scroll {
    margin-top: 4vw;
    overflow: hidden; /* Hide overflowing elements */
    padding: 20px 0;
    position: relative;
    width: 100%; /* Full width of the screen */
}

/* Image container */
#container {
    display: flex; /* Place images horizontally */
    animation: slide 10s linear infinite; /* Smooth infinite animation */
}

/* Individual images */
#container img {
    height: 14vw;
    width: 19vw;
    margin: 0 20px;
    border-radius: 10px;
    object-fit: cover; /* Ensure images fit nicely */
    cursor: pointer;
}

/* Pause animation on hover */
#scroll:hover #container {
    animation-play-state: paused;
}

/* Keyframes for the scrolling effect */
@keyframes slide {
    from {
        transform: translateX(0); /* Start at the initial position */
    }
    to {
        transform: translateX(-100%); /* Move halfway across (adjust based on duplication) */
    }
}
