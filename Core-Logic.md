# **1. Project Structure**

```scss
src/
├── components/
│   ├── PromotionModal
│   ├── Board.js
│   ├── Square.js
│   ├── Piece.js
│   └── Player.js
│   └── Loading.js
│   └── GameInfo.js
├── context/
│   └── BoardContext.js
│   └── PromotionContext.js
├── utils/
│   ├── index.js
│   ├── moves.js
│   ├── rules.js
├── App.js
└── index.js

```

# **2. Game State**

We'll use a 9x9 matrix to represent the game board. Each cell in the matrix will contain information about the piece occupying that square.

```tsx
const initialState = {
  board: [
    [{ piece: 'L', player: 2 }, { piece: 'N', player: 2 }, { piece: 'S', player: 2 }, { piece: 'G', player: 2 }, { piece: 'K', player: 2 }, { piece: 'G', player: 2 }, { piece: 'S', player: 2 }, { piece: 'N', player: 2 }, { piece: 'L', player: 2 }],
    [null, { piece: 'R', player: 2 }, null, null, null, null, null, { piece: 'B', player: 2 }, null],
    [{ piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }, { piece: 'P', player: 2 }],
    [null, null, null, null, null, null, null, null, null],
    [null, null, null, null, null, null, null, null, null],
    [null, null, null, null, null, null, null, null, null],
    [{ piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }, { piece: 'P', player: 1 }],
    [null, { piece: 'B', player: 1 }, null, null, null, null, null, { piece: 'R', player: 1 }, null],
    [{ piece: 'L', player: 1 }, { piece: 'N', player: 1 }, { piece: 'S', player: 1 }, { piece: 'G', player: 1 }, { piece: 'K', player: 1 }, { piece: 'G', player: 1 }, { piece: 'S', player: 1 }, { piece: 'N', player: 1 }, { piece: 'L', player: 1 }],
  ],
  currentPlayer: 1,
  selectedPiece: null,
};
```

# **3. Context and Reducer**

```tsx
export interface GameState {
  board: BoardState;
  currentPlayer: number;
  selectedPiece: {
    row: number;
    col: number;
  } | null;
  validMoves: IPosition[];
}

const BoardContext = createContext();

const boardReducer = (state, action) => {
  switch (action.type) {
    case 'SELECT_PIECE':
      // Execute "getValidMoves" to get valid moves
    case 'MOVE_PIECE':
      // Update the piece's position on the board and clear its previous location
      // board[to.row][to.col] = board[from.row][from.col];
      // board[from.row][from.col] = null;
    case 'PROMOTE_PIECE':
      // Added "+" to piece
      // For example: "R" to "R+" 
    default:
      return state;
  }
};

```

```tsx
interface PromotionState {
  suggestPromotion: { row: number; col: number } | null;
}

const PromotionContext = createContext();

const promotionReducer = (state, action) => {
  switch (action.type) {
    case 'CHECK_PROMOTION':
      // Handle check promotion to set suggested promotion
    case 'CLEAR_SUGGEST_PROMOTION':
      // Handle clear promotion after user confirm to promote or not
    default:
      return state;
  }
};

```

# 4. Movements

We have two types of movements in our Shogi game: Linear and Directional.

```tsx
export const addDirectionalMoves = ({
  player,
  directions,
  position,
  addMoveFunction,
}: {
  player: number;
  directions: DirectionalMove[];
  position: IPosition;
  addMoveFunction: (r: number, c: number) => void;
}) => {
  const { row, col } = position;

  for (const direction of directions) {
    switch (direction) {
      case "Forward":
        player === 1
          ? addMoveFunction(row - 1, col)
          : addMoveFunction(row + 1, col);
        break;
      case "Backward":
        player === 1
          ? addMoveFunction(row + 1, col)
          : addMoveFunction(row - 1, col);
        break;
      
      ...

      default:
        break;
    }
  }
};

export const addLinearMoves = ({
  board,
  player,
  directions,
  position,
  addMoveFunction,
}: {
  board: BoardState;
  player: number;
  directions: LinearMove[];
  position: IPosition;
  addMoveFunction: (r: number, c: number) => void;
}) => {
  const { row, col } = position;

  for (const direction of directions) {
    switch (direction) {
      case "Forward":
        for (
          let r = player === 1 ? row - 1 : row + 1;
          isWithinBoard(r, col);
          player === 1 ? r-- : r++
        ) {
          addMoveFunction(r, col);

          // Don't need add more moves if we catch a piece
          if (board[r][col]) break;
        }
        break;
 
      ...
     
      default:
        break;
    }
  }
};
```

To determine valid moves for each piece:

```tsx

export const getValidMoves = (
  board: BoardState,
  piece: IPiece,
  position: IPosition
): IPosition[] => {
  const { row, col } = position;
  const validMoves: IPosition[] = [];

  const addMove = (r: number, c: number) => {
    if (
      isWithinBoard(r, c) &&
      isEmptyOrCapturableSquare(board, r, c, piece.player)
    ) {
      validMoves.push({ row: r, col: c });
    }
  };

  switch (piece.piece) {
    case "P": // Pawn
      addDirectionalMoves({
        player: piece.player,
        directions: [DirectionalMove.Forward],
        position: { row, col },
        addMoveFunction: addMove,
      });
      break;

    case "L": // Lance
      addLinearMoves({
        board,
        player: piece.player,
        directions: [LinearMove.Forward],
        position: { row, col },
        addMoveFunction: addMove,
      });
      break;

     ...
  }

  return validMoves;
};

```

# 5. Promotion Rules

When a user makes a move, we trigger the `CHECK_PROMOTION` action in the `PromotionContext`.

```tsx
dispatch({
  type: "MOVE_PIECE",
  payload: {
    from: { row: selectedPiece.row, col: selectedPiece.col },
    to: { row, col },
  },
});

promotionDispatch({
  type: "CHECK_PROMOTION",
  payload: {
    piece: board[selectedPiece.row][selectedPiece.col] as IPiece,
    from: { row: selectedPiece.row, col: selectedPiece.col },
    to: { row, col },
  },
});
```

This action will: 
- Evaluates if the piece has entered, moved within, or exited the promotion zone.
- Determines if the piece is eligible for promotion based on its type and current location.
- If promotion is possible, it presents the user with the option to promote the piece.

```tsx
export const canPromote = (
  piece: IPiece,
  fromRow: number,
  toRow: number
): boolean => {
  // King and Gold and already promoted pieces can't promote
  if (piece.piece === "K" || piece.piece === "G" || piece.piece.endsWith("+"))
    return false;

  // Define promotion zones
  const promotionZone = piece.player === 1 ? [0, 1, 2] : [6, 7, 8];

  // Check if the piece is moving into, within, or from the promotion zone
  return promotionZone.includes(toRow) || promotionZone.includes(fromRow);
};
```

```tsx
case "CHECK_PROMOTION":
  const { piece, from, to } = action.payload;

  if (canPromote(piece, from.row, to.row)) {
    return {
      ...state,
      suggestPromotion: { row: to.row, col: to.col },
    };
  }

  return state;
```

The `suggestPromotion` value will trigger the display of a modal

```tsx
const PromotionModal: React.FC<PromotionModalProps> = () => {
  const { state } = usePromotion();

  const { suggestPromotion } = state;

  if (!suggestPromotion) return null;

  return (
    <div className="modal-backdrop">
      <div className="modal">
        <Suspense fallback={<Loading />}>
          <PromotionModalContent suggestPromotion={suggestPromotion} />
        </Suspense>
      </div>
    </div>
  );
};
```

If the user chooses to promote, we'll call the `PROMOTE_PIECE` action from the `BoardContext` to execute the promotion

```tsx
boardDispatch({
  type: "PROMOTE_PIECE",
  payload: suggestPromotion,
});
```

After all, we will clear `suggestPromotion` value to hide modal

```tsx
promotionDispatch({ type: "CLEAR_SUGGEST_PROMOTION" });

```